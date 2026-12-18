# Component Architecture Specification

## Purpose

This document specifies the platform's components, their interfaces, and how they connect. The component diagram is built from it.

## System boundary

**Inside:** UI clients, API Gateway, services, detection and training workers, messaging, repositories, Model Registry, and the database.

**Outside:**

| Element | Interface it provides | Why it is external |
|---|---|---|
| Actors: Incident analyst, Model reviewer, Stream manager | — | People. Web UI, CLI, and REST are interfaces of the platform, not actors. |
| Identity Provider (OIDC) | `IOidc` | Issues tokens; the platform only validates them. |
| Video Sources (IP cameras, RTSP) | `IVideoSource` | Owned by customers; the platform reads, probes, and restarts them. |
| Notification Gateway (Email / SMS / Push) | `INotifyDelivery` | Delivery is out of scope. |
| Kubernetes | `IJobOrchestration` | Runs pods and training jobs and probes `/healthz`. |
| ArgoCD | — | Deploys pods through Kubernetes; no runtime interface. |

## components

| ID | Component | Stereotype | Responsibility | Provides | Requires |
|---|---|---|---|---|---|
| C01 | Web UI | UI | Browser client for all user operations (NFR-05, NFR-06). | — | `IRestApi` |
| C02 | CLI | UI | Command-line client for the same operations (NFR-06). | — | `IRestApi` |
| C03 | API Gateway | API | Single REST entry point: authenticates (services authorize, AD-3), routes, maps errors (`401/403/409/422`), caps load at 50 users with `503` (NFR-02). | `IRestApi` | `IAuthN`, `IStreamMgmt`, `IIncidentQuery`, `IMetricsRecording`, `IFineTuning` |
| C04 | Auth Service | service | Validates tokens, checks role and organization on every route, logs denials (NFR-03). | `IAuthN`, `IAccessPolicy` | `IOidc`, `IUserRepo`, `IAuditLog` |
| C05 | Stream Service | service | Registers, updates, activates, and restarts streams. | `IStreamMgmt` | `IAccessPolicy`, `IStreamRepo`, `IVideoSource`, `IRunnerControl` |
| C06 | Stream Health Monitor | service | Probes active streams; marks dead ones degraded and publishes `stream.degraded`. | — | `IStreamRepo`, `IVideoSource`, `IRunnerControl`, `IEventBus` |
| C07 | Incident Service | service | Latest incidents and period analysis with validation and paging (AD-1, AD-2). | `IIncidentQuery` | `IAccessPolicy`, `IIncidentRepo`, `IStreamRepo`, `IReportRender` |
| C08 | Report Renderer | service | Builds the report's charts and table. | `IReportRender` | — |
| C09 | Notification Service | service | On `incident.detected`, records alerts and sends them by priority (AD-5). On `stream.degraded`, notifies the stream's organization users who have `can_manage_streams` (lab-3 UC-01.2). | — | `IEventBus`, `IIncidentRepo`, `IUserRepo`, `INotifyDelivery` |
| C10 | Metrics Servic | service | Validates and stores evaluation metrics; publishes `metrics.recorded`. | `IMetricsRecording` | `IAccessPolicy`, `IIncidentRepo`, `IMlRepo`, `IEventBus` |
| C11 | Fine-tuning Service | service | Builds the labeled set (`TP/FN` → fight, `TN/FP` → no-fight); `409` if empty, else queues a job and returns `202`. | `IFineTuning` | `IAccessPolicy`, `IMlRepo`, `IJobOrchestration` |
| C12 | Frame Ingestor | worker | Pulls frames from video sources into per-stream queues. | — | `IVideoSource`, `IFrameQueue` |
| C13 | Data-stream Runner | worker | Runs the figt detector, writes incidents, publishes `incident.detected`, exits safely (NFR-04). | `IRunnerControl` | `IFrameQueue`, `IModelArtifacts`, `IIncidentRepo`, `IEventBus`, `IHeartbeat` |
| C14 | Queue Watchdog | worker | Tracks runner heartbeats, answers `/healthz`, stops stalled runners. | `IHeartbeat`, `IHealthProbe` | `IRunnerControl` |
| C15 | Training Runner | worker | Trains on the job's data, reports progress, saves the model. | `ITrainingRun` | `IMlRepo`, `IModelArtifacts` |
| C16 | Model Registry | worker | Stores model versions and serves the current one. | `IModelArtifacts` | — |
| C17 | Message Queue | messaging | Per-stream frame queues with ack/nack and requeue. | `IFrameQueue` | — |
| C18 | Event Bus | messaging | Domain events: `incident.detected` (→ C09), `stream.degraded` (→ C09, C25), `metrics.recorded`. Events carry `streamId` and `organizationId`. | `IEventBus` | — |
| C19 | User Repository | repository | `USERS`, `ROLES`, `ORGANIZATIONS` | `IUserRepo` | `ISql` |
| C20 | Stream Repository | repository | `VIDEO_STREAMS`, `LOCATIONS` | `IStreamRepo` | `ISql` |
| C21 | Incident Repository | repository | `INCIDENTS`, `INCIDENT_RECIPIENTS`, `INCIDENT_ALERTS` | `IIncidentRepo` | `ISql` |
| C22 | ML Repository | repository | `EVALUATION_METRICS_RECORDS`, `TRAINING_JOBS` | `IMlRepo` | `ISql` |
| C23 | Audit Log Repository | repository | `ACCESS_AUDIT_LOG` | `IAuditLog` | `ISql` |
| C24 | Relational Database | database | Stores lab-1 entities | `ISql` | — |
| C25 | Stream Recovery Worker | worker | On `stream.degraded`, restarts the video source; on success clears `degraded` and resumes the runner. This is the lab-3 Recovery Worker path that bypasses the Stream Service. | — | `IEventBus`, `IVideoSource`, `IStreamRepo`, `IRunnerControl` |

## Interfaces


| Interface | Provider | Key operations |
|---|---|---|
| `IRestApi` | C03 | `GET /incidents/latest`, `GET /incidents/analysis`, `POST /streams`, `POST /streams/{id}/restart`, `POST /evaluation-metrics`, `POST /fine-tuning` |
| `IAuthN` | C04 | `validate(token) → principal` |
| `IAccessPolicy` | C04 | `authorize(principal, permission, ownerOrgId)` |
| `IStreamMgmt` | C05 | `register`, `update`, `setActive`, `restart` |
| `IIncidentQuery` | C07 | `getLatest(orgId)`, `analyze(streamId, start, end, page)` |
| `IReportRender` | C08 | `render(incidents, aggregates)` |
| `IMetricsRecording` | C10 | `createRecords(payload, orgId)` |
| `IFineTuning` | C11 | `startFineTuning(orgId) → jobId \| conflict` |
| `IRunnerControl` | C13 | `suspend`, `resume`, `requestSafeExit` |
| `IHeartbeat` | C14 | `heartbeat(timestamp)` |
| `IHealthProbe` | C14 | `GET /healthz` (used by Kubernetes) |
| `ITrainingRun` | C15 | `start(jobId)` (used by Kubernetes) |
| `IModelArtifacts` | C16 | `save(model)`, `getCurrent()` |
| `IFrameQueue` | C17 | `publish`, `consume`, `ack`, `nack` |
| `IEventBus` | C18 | `publish`, `subscribe` |
| `IUserRepo`, `IStreamRepo`, `IIncidentRepo`, `IMlRepo`, `IAuditLog` | C19–C23 | Data access for their entities |
| `ISql` | C24 | SQL |
| `IOidc` | Identity Provider | Token validation (JWKS) |
| `IVideoSource` | Video Sources | `readFrames`, `probe`, `restart` |
| `INotifyDelivery` | Notification Gateway | `send(recipient, type, payload)` |
| `IJobOrchestration` | Kubernetes | `launchRunner(jobId)` |

## Data-model extensions

Lab-2 proposed these, this work takes them:

- `VIDEO_STREAMS.degraded`
- `EVALUATION_METRICS_RECORDS` (`FP/TP/TN/FN`)
- `TRAINING_JOBS`
- `ACCESS_AUDIT_LOG`
- `ROLES.can_review_model`

## 6. Architecture decisions

- **AD-1 — Latest incidents:** up to 20, newest first (lab-2 REQ-07 overrides lab-3's confidence order).
- **AD-2 — Analysis period:** start included, end excluded, invalid or missing bounds are rejected. C07 validates on the server. Page size is 50 by default, 100 max (NFR-01).
- **AD-3 — Authorization everywhere:** every request is authenticated, and every service checks access, including fine-tuning. A denial returns `403` with no data.
  - C03 only checks the token. Each service checks access through C04, because only the service knows who owns the resource.
  - This replaces lab-3 UC-02.1 and UC-02.2, where the API Gateway authorizes. It follows lab-3 UC-04.1 instead.

| Route | Permission |
|---|---|
| Incidents (latest, analysis) | `can_view_incidents` |
| Streams (create, restart) | `can_manage_streams` |
| Evaluation metrics, fine-tuning | `can_review_model` |

- **AD-4 — Async messaging:** events go through C18 so detection never waits on notifications; frames go through C17 so work can be requeued on shutdown (NFR-04).
- **AD-5 — Notifications:** C09 records an alert per incident and sends it to each recipient by `latency_priority`; no priority means highest (lab-1). C09 only decides who and when; delivery is done by the external Notification Gateway, which lab-2 keeps out of scope.

## 7. Traceability

| Component | Requirements | Earlier labs |
|---|---|---|
| C01–C03 UI, API Gateway | NFR-02, 03, 05, 06 | lab-3/lab-4 interface and gateway |
| C04 Auth Service | NFR-03 | lab-3 UC-04.1 (AD-3) |
| C05–C06, C25 Stream Service, Health Monitor, Recovery Worker | REQ-02 | lab-3 UC-01.2 |
| C07–C08 Incident Service, Report Renderer | REQ-03, 07, 08, 09, NFR-01 | lab-3 UC-02.x |
| C09 Notification Service | REQ-02 (degraded alert), AD-5 | lab-1, lab-3 UC-01.2 |
| C10 Metrics Service | REQ-04 | lab-3 UC-03.1 |
| C11, C15, C16 Fine-tuning, Training, Registry | REQ-05 | lab-3 UC-03.2, lab-4 |
| C12–C14, C17 Detection runtime, Message Queue | REQ-02, NFR-04 | lab-3 UC-01.1 |
| C18 Event Bus | — | lab-3 |
| C19–C24 Repositories, Database | NFR-03 | lab-1 ER model |