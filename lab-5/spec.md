# Lab 5 — Component Architecture Specification

## 1. Purpose

This document specifies the component architecture of the **Affray Notifier
Platform**: its modules, their provided and required interfaces, dependencies,
the system boundary, and external integrations. The diagram is
[component-diagram.mmd](./component-diagram.mmd); the traceability audit is
[audit.md](./audit.md) and the defense is [DEFENSE.md](./DEFENSE.md).

The components realize the data model in [lab-1](../lab-1/er-data-model.mmd),
the requirements in [lab-2](../lab-2/requirements/EARS.md), the interactions in
[lab-3](../lab-3/Sequence-diagrams.md), and the fine-tuning process in
[lab-4](../lab-4/UC-03.2-activity.mmd).

## 2. System boundary

**Inside the boundary:** UI clients, API Gateway, services, detection and ML
workers, messaging, Data Access repositories, and the relational database.

**Outside the boundary:**

| Element | Kind | Reason |
|---|---|---|
| Incident analyst, Stream manager, Model reviewer | Actors | Organization users with different role permissions. |
| Identity Provider — OAuth 2.0 / OIDC | External integration | Issues and signs tokens; the platform only validates them. |
| Video Sources — IP cameras / RTSP | External integration | Owned by customer organizations; the platform reads frames, probes, and restarts them. |
| Notification Gateway — Email / SMS / Push | External integration | Delivery channels behind `notification_type`; delivery itself is out of scope. |
| Kubernetes + ArgoCD | External platform | Runs pods and jobs, probes `/healthz`, recreates failed runners. |

Payment is not applicable: no model has billing or payment entities. Public
training datasets are used offline and are not a runtime dependency.

Web UI, CLI, and REST are interfaces of the platform, not actors. REST is the
API Gateway's provided interface `IRestApi`.

## 3. Modules

Stereotypes: `«UI»`, `«API»`, `«service»`, `«worker»`, `«repository»`.
Data that the components need beyond the baseline ER model is defined in
§3.7.

### 3.1 UI

| ID | Component | Responsibility | Provides | Requires |
|---|---|---|---|---|
| C01 | Web UI | Analysis, latest incidents, stream management, metrics, fine-tuning; English text; latest two releases of major browsers. | — | `IRestApi` |
| C02 | CLI | Same operations from the command line; English text. | — | `IRestApi` |

### 3.2 API

| ID | Component | Responsibility | Provides | Requires |
|---|---|---|---|---|
| C03 | API Gateway | Single REST entry point: token check, routing, error mapping 401/403/409/422, limit of 50 concurrent users with `503 + Retry-After`. | `IRestApi` | `IAuthN`, `IStreamMgmt`, `IIncidentQuery`, `IMetricsRecording`, `IFineTuning` |

### 3.3 Services

| ID | Component | Responsibility | Provides | Requires |
|---|---|---|---|---|
| C04 | Auth Service | Validates OIDC tokens, resolves the principal, and enforces the permission and organization checks of AD-2; logs denied attempts. | `IAuthN`, `IAccessPolicy` | `IOidc`, `IUserRepo` |
| C05 | Stream Service | Registers, updates, activates/deactivates, and restarts streams. | `IStreamMgmt` | `IAccessPolicy`, `IStreamRepo`, `IVideoSource`, `IRunnerControl` |
| C06 | Stream Health Monitor | Probes active, non-degraded streams; marks dead streams degraded and suspends their processing. | — | `IStreamRepo`, `IVideoSource`, `IRunnerControl`, `IEventBus` |
| C07 | Incident Service | Latest incidents, analysis by stream and period with server-side period validation, paging and daily aggregates, incident resolution. | `IIncidentQuery` | `IAccessPolicy`, `IIncidentRepo`, `IStreamRepo` |
| C08 | Notification Service | On `incident.detected`, creates recipient and alert records and dispatches by effective latency priority. | — | `IEventBus`, `IIncidentRepo`, `IUserRepo`, `INotifyDelivery` |
| C09 | Metrics Service | Validates and stores evaluation-metrics records; publishes `metrics.recorded`. | `IMetricsRecording` | `IAccessPolicy`, `IIncidentRepo`, `IMlRepo`, `IEventBus` |
| C10 | Fine-tuning Service | Maps reviewed records to labels, rejects an empty labeled set with 409, creates a queued job, and launches it as a Kubernetes job. | `IFineTuning` | `IAccessPolicy`, `IMlRepo`, `IK8sJobs` |

### 3.4 Detection and ML runtime

| ID | Component | Responsibility | Provides | Requires |
|---|---|---|---|---|
| C11 | Frame Ingestor | Pulls frames from active video sources into per-stream queues. | — | `IVideoSource`, `IFrameQueue` |
| C12 | Data-stream Runner | Runs the temporal fight detector on frame sequences, writes unresolved incidents, publishes `incident.detected`, sends heartbeats, suspends/resumes streams, exits safely. | `IRunnerControl` | `IFrameQueue`, `IModelArtifacts`, `IIncidentRepo`, `IEventBus`, `IHeartbeat` |
| C13 | Queue Watchdog | Tracks heartbeats, answers liveness probes, requests a safe exit on stall. | `IHeartbeat`, `IHealthProbe` | `IRunnerControl` |
| C14 | Training Runner | Loads labeled instances, trains with parallel progress reporting, saves the model, marks the job completed. | `ITrainingRun` | `IMlRepo`, `IModelArtifacts` |
| C15 | Model Registry | Stores versioned models and serves the current one. | `IModelArtifacts` | — |

### 3.5 Messaging

| ID | Component | Responsibility | Provides |
|---|---|---|---|
| C16 | Message Queue | Per-stream frame queues with ack and requeue. | `IFrameQueue` |
| C17 | Event Bus | Domain events `incident.detected`, `stream.degraded`, `metrics.recorded`. | `IEventBus` |

### 3.6 Data Access and database

Each repository owns a disjoint set of tables; only repositories use `ISql`.

| ID | Repository | Provides | Owns tables | Requires |
|---|---|---|---|---|
| R1 | UserRepository | `IUserRepo` | `ORGANIZATIONS`, `USERS`, `ROLES`, `AUDIT_EVENTS` | `ISql` |
| R2 | StreamRepository | `IStreamRepo` | `VIDEO_STREAMS` incl. `degraded`, `LOCATIONS` | `ISql` |
| R3 | IncidentRepository | `IIncidentRepo` | `INCIDENTS`, `INCIDENT_RECIPIENTS`, `INCIDENT_ALERTS` | `ISql` |
| R4 | ModelDataRepository | `IMlRepo` | `EVALUATION_METRICS_RECORDS`, `TRAINING_JOBS`, `TRAINING_JOB_RECORDS` | `ISql` |
| DB | Relational Database | `ISql` | all tables | — |

All eight baseline entities belong to exactly one repository, R1–R3; the
extension tables of §3.7 belong to R1, R2, and R4.

### 3.7 Data extensions

The baseline ER model does not cover stream degradation, evaluation and
fine-tuning, identity mapping, or access auditing, although the interactions
and the fine-tuning process rely on them. The architecture defines them here
so that no component depends on undefined data.

| Table / attribute | Owner | Columns | Used by |
|---|---|---|---|
| `VIDEO_STREAMS.degraded` | R2 | `boolean`, `false` on creation | Stream Service, Health Monitor |
| `ROLES.can_review_model` | R1 | `boolean`; submit evaluation metrics and request fine-tuning | Auth Service |
| `USERS.external_subject` | R1 | `string`, unique; the IdP `sub` claim | Auth Service |
| `EVALUATION_METRICS_RECORDS` | R4 | `id` PK; `incident_id` FK → `INCIDENTS`; `submitted_by_user_id` FK → `USERS`; `metric` ∈ {`FP`, `TP`, `TN`, `FN`} or `NULL`; `status` ∈ {`submitted`, `reviewed`}, initial `submitted`; `created_at`; `reviewed_at` nullable | Metrics Service, Fine-tuning Service |
| `TRAINING_JOBS` | R4 | `id` PK; `organization_id` FK → `ORGANIZATIONS`; `requested_by_user_id` FK → `USERS`; `status` ∈ {`queued`, `running`, `completed`, `failed`}; `progress`; `model_version` nullable; `created_at`; `completed_at` nullable | Fine-tuning Service, Training Runner |
| `TRAINING_JOB_RECORDS` | R4 | PK and FKs `training_job_id` → `TRAINING_JOBS`, `evaluation_record_id` → `EVALUATION_METRICS_RECORDS`; `label` ∈ {`fight`, `no_fight`} | Fine-tuning Service, Training Runner |
| `AUDIT_EVENTS` | R1 | `id` PK; `user_id` FK → `USERS`, nullable for an invalid token; `resource_type`; `resource_id`; `action`; `outcome`; `occurred_at` | Auth Service |

Model files are not stored in the database: the Model Registry keeps them, and
`TRAINING_JOBS.model_version` refers to the version it returns. An
evaluation record's organization is derived through its incident and stream,
so it is not duplicated.

## 4. Interfaces

### 4.1 Internal

| Interface | Provider | Consumers | Operations / contract |
|---|---|---|---|
| `IRestApi` | API Gateway | Web UI, CLI | `POST /streams`, `PATCH /streams/{id}`, `POST /streams/{id}/restart`, `GET /incidents/analysis?stream&start&end&page&pageSize`, `GET /incidents/latest`, `POST /incidents/{id}/resolve`, `POST /evaluation-metrics`, `POST /fine-tuning`. Statuses 200, 201, 202, 401, 403, 409, 422, 503 + `Retry-After`. |
| `IAuthN` | Auth Service | API Gateway | `validate(token) → Principal{userId, orgId, permissions} \| Invalid` |
| `IAccessPolicy` | Auth Service | Stream, Incident, Metrics, Fine-tuning services | `canAccess(principal, ownerOrgId, permission) → allow \| deny`; the permission per route is fixed by AD-2; a deny reveals no records or counts and is logged. |
| `IStreamMgmt` | Stream Service | API Gateway | `register(stream) → id` with `degraded = false`, `update`, `setActive`, `restart(id)` |
| `IIncidentQuery` | Incident Service | API Gateway | `getLatest` → at most 20, `created_at DESC, id DESC`; `analyze(streamId, start, end, page, pageSize)` → `created_at ∈ [start, end)`, page 50 by default, 100 max, `ValidationError` if an endpoint is missing or `start >= end`, empty result with `totalCount = 0`; `resolve(id, comment)` sets `resolved`, `resolved_at`, `resolved_by_user_id`. |
| `IMetricsRecording` | Metrics Service | API Gateway | `createRecords([{incidentId, metric ∈ {FP, TP, TN, FN, null}}]) → ids \| ValidationError \| AccessDenied` |
| `IFineTuning` | Fine-tuning Service | API Gateway | `startFineTuning() → Accepted(jobId) \| NothingToTrain` |
| `IRunnerControl` | Data-stream Runner | Stream Service, Health Monitor, Watchdog | `suspend(streamId)`, `resume(streamId)`, `requestSafeExit(reason)`: stop intake ≤ 5 s, release in-flight work ≤ 25 s, exit ≤ 30 s |
| `IHeartbeat` | Queue Watchdog | Data-stream Runner | `heartbeat(runnerId, timestamp)`, one-way |
| `IHealthProbe` | Queue Watchdog | Kubernetes | `GET /healthz → 200 \| 503` |
| `ITrainingRun` | Training Runner | Kubernetes | `start(jobId)`, asynchronous |
| `IModelArtifacts` | Model Registry | Data-stream Runner, Training Runner | `save(model) → version`, `loadCurrent() → model` |
| `IFrameQueue` | Message Queue | Frame Ingestor, Data-stream Runner | `publish`, `consume`, `ack`, `requeue` |
| `IEventBus` | Event Bus | Runner, Health Monitor, Metrics Service publish; Notification Service subscribes | `incident.detected`, `stream.degraded`, `metrics.recorded` |
| `IUserRepo` | R1 | Auth Service, Notification Service | `findBySubject(sub)`, `findUser`, `findRole`, `findOrgUsers(orgId, permission)`, `appendAuditEvent(event)` |
| `IStreamRepo` | R2 | Stream Service, Health Monitor, Incident Service | `insert`, `update`, `findActiveNotDegraded`, `setDegraded`, `findOwnerOrg`, `findMetadata` |
| `IIncidentRepo` | R3 | Runner, Incident, Notification, Metrics services | `create`, `findByStreamAndRange`, `count`, `dailyAggregates`, `findLatest`, `findOwnerOrg`, `resolve`, `addRecipients`, `createAlert` |
| `IMlRepo` | R4 | Metrics Service, Fine-tuning Service, Training Runner | `createRecords(records)` with status `submitted`, `findReviewed(orgId)`, `createJob(orgId, userId, labeledRecords) → jobId` with status `queued`, `loadInstances(jobId)`, `updateProgress`, `complete(jobId, modelVersion)` |
| `ISql` | Relational Database | R1–R4 | SQL over a connection pool |

### 4.2 External

| Interface | External provider | Internal consumer | Contract |
|---|---|---|---|
| `IOidc` | Identity Provider | Auth Service | Authorization-code login, signed JWT tokens, JWKS. |
| `IVideoSource` | Video Sources | Frame Ingestor, Health Monitor, Stream Service | RTSP frames, last-frame probe, `restart()`. |
| `INotifyDelivery` | Notification Gateway | Notification Service | `send(channel, user, message, priority)`; no delivery guarantee is specified. |
| `IK8sJobs` | Kubernetes | Fine-tuning Service | Create a training job that starts the Training Runner. |

Kubernetes is also a consumer of the internal `IHealthProbe` and
`ITrainingRun`.

## 5. Main flows

| Flow | Path |
|---|---|
| Detection | Video Sources → Frame Ingestor → Message Queue → Data-stream Runner → IncidentRepository; Runner → Event Bus → Notification Service → Notification Gateway |
| Runner safe exit | Runner → Watchdog heartbeat; Kubernetes → Watchdog `/healthz`; Watchdog → Runner `requestSafeExit` |
| Dead stream | Health Monitor probes the source, sets `degraded`, suspends the Runner; restart: API → Stream Service → source `restart` → Runner `resume` |
| Incident review | UI → API Gateway → Auth → Incident Service → Access Policy → IncidentRepository |
| Record metrics | UI → API Gateway → Auth → Metrics Service → IncidentRepository, ModelDataRepository → Event Bus |
| Fine-tuning | UI → API Gateway → Auth → Fine-tuning Service → ModelDataRepository → Kubernetes → Training Runner → Model Registry |

## 6. Architecture decisions

### AD-1. Incident query contract

The interaction model and the requirements disagree on incident queries: the
latest-incidents sequence sorts by `confidence` with a client-chosen
`limit`, and the analysis sequence validates `from <= to` only in the
Interface and has no paging. The component contract follows the requirements,
because they are the acceptance source:

| Aspect | Interaction model | Component contract `IIncidentQuery` |
|---|---|---|
| Latest incidents order | `confidence DESC` | `created_at DESC, id DESC` — REQ-07 |
| Latest incidents size | `limit = N` from the client | at most 20, no client limit — REQ-07 |
| Period semantics | `from <= to` | `created_at >= start AND created_at < end` — REQ-03 |
| Invalid period | rejected in the Interface | rejected by the Incident Service with `ValidationError` → `422`, no incidents queried — REQ-08 |
| Empty result | empty-state summary | empty collection, `totalCount = 0`, not an error — REQ-09 |
| Paging | none | `page`, `pageSize` default 50, max 100 — NFR-01 |

Validation belongs to the Incident Service, not to the UI: REST and CLI
clients call `IRestApi` directly and must hit the same rule. A check in the Web
UI is only a convenience.

### AD-2. Authorization on every route

The interaction and process models authorize some calls but not others: the
fine-tuning flow goes from the API Gateway to the Fine-tuning Service without
an authorization step, stream registration and restart do not check
`can_manage_streams`, and metrics recording checks only organization
membership. The architecture applies one rule to every route:

1. The API Gateway calls `IAuthN.validate` for every `IRestApi` request; a
   missing or invalid token returns `401` and reaches no service.
2. The service that owns the resource calls `IAccessPolicy.canAccess` with the
   route's permission and the resource's owner organization before reading or
   writing data.
3. A deny returns `403` with no records or counts and appends an
   `AUDIT_EVENTS` row.

| Route | Service | Permission | Owner organization |
|---|---|---|---|
| `POST /streams` | Stream Service | `can_manage_streams` | principal's organization |
| `PATCH /streams/{id}`, `POST /streams/{id}/restart` | Stream Service | `can_manage_streams` | `VIDEO_STREAMS.organization_id` |
| `GET /incidents/analysis` | Incident Service | `can_view_incidents` | the selected stream's organization |
| `GET /incidents/latest` | Incident Service | `can_view_incidents` | principal's organization |
| `POST /incidents/{id}/resolve` | Incident Service | `can_resolve_incident` | the incident's stream organization |
| `POST /evaluation-metrics` | Metrics Service | `can_review_model` | each incident's stream organization |
| `POST /fine-tuning` | Fine-tuning Service | `can_review_model` | principal's organization; only its reviewed records are used |

Internal callers — the Health Monitor and Watchdog using `IRunnerControl` —
run inside the boundary and are not user requests; a restart by an operator
always goes through `POST /streams/{id}/restart`.

## 7. Open questions

1. Notification recipient selection and the latency-priority scale.
