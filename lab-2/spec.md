# Requirements and Use Cases

## 1. Purpose and system boundary

The Affray Notifier Platform monitors video streams, records detected incidents,
and lets authorized organization users review them. This specification refines
the incident-analysis use case from [lab-1](../lab-1/spec.md).

Web UI, CLI, and REST are interfaces of the platform, not actors. The system
boundary and external actors are shown in the
[Use Case diagram](./Use-Case-Diagram.mmd).

## 2. Actors and goals

| Actor | Goal | Lab-1 model alignment |
|---|---|---|
| Organization user (general actor) | Use platform capabilities available to their role and organization. | `USERS`, `ROLES`, `ORGANIZATIONS` |
| Incident analyst | Find and review incidents for a video stream and time period. | A `USERS` record whose role has `can_view_incidents` |
| Model reviewer | Submit reviewed evaluation metrics and request fine-tuning. | Proposed actor goal; no matching permission or evaluation-record entity is defined in `lab-1` |

The incident analyst and model reviewer specialize the general
organization-user actor in the diagram. The exact role names are analysis
labels; `lab-1` specifies permission flags, not named roles. Its
`can_manage_streams` and `can_resolve_incident` permissions are not goals in
this lab's selected use cases. Stream degradation and safe runner shutdown
remain system behaviors, not actor goals. A user interface or a data stream
is not an actor.

## 3. Use cases

### UC-02 — Analyze incidents by source and period

The incident analyst selects one video stream and a UTC start/end period. The
platform validates the period, authorizes access to the stream's organization,
and returns matching incidents. The period is start-inclusive and end-exclusive
(`created_at >= start` and `created_at < end`). In this use case, "source"
means a `VIDEO_STREAMS` record; the incident-to-source relationship is
`INCIDENTS.video_stream_id`.

The four main and alternate outcomes are specified in
[Gherkin.md](./requirements/Gherkin.md): successful analysis, invalid period,
cross-organization denial, and no matching incidents.

### Supporting use cases

- **UC-02a — View latest incidents:** return at most 20 incidents, ordered by
  `created_at` descending, then `id` descending to break ties.
- **UC-03 — Record and use evaluation metrics:** store reviewed metrics and
  request model fine-tuning. These capabilities require the proposed schema
  extensions listed below; they are not entities in the current `lab-1` model.

Runner shutdown and dead-stream isolation are system-level acceptance
behaviors, not use cases initiated by an actor.

## 4. Data-model audit

The selected use case maps to existing entities as follows:

| Use-case concept | Existing entity/attribute | Relationship |
|---|---|---|
| Analyst identity and permissions | `USERS`, `ROLES.can_view_incidents` | `USERS.role_id` references `ROLES.id` |
| Analyst organization | `USERS.organization_id`, `ORGANIZATIONS` | Organization membership |
| Selected source | `VIDEO_STREAMS` | `INCIDENTS.video_stream_id` references `VIDEO_STREAMS.id` |
| Incident time and ordering | `INCIDENTS.created_at`, `INCIDENTS.id` | Used for period filtering and deterministic ordering |
| Incident confidence | `INCIDENTS.confidence` | Displayable incident attribute; not a substitute for recency |
| Source organization | `VIDEO_STREAMS.organization_id` | Used to enforce the organization boundary |

The base ER model contains `USERS`, `ROLES`, `ORGANIZATIONS`, `VIDEO_STREAMS`,
and `INCIDENTS`; it does **not** contain a `degraded` attribute or
`EVALUATION_METRICS_RECORDS`. Those are proposed extensions, not existing
`lab-1` entities:

- Add `VIDEO_STREAMS.degraded BOOLEAN NOT NULL DEFAULT FALSE` if degraded
  stream state is accepted as a persistent domain attribute.
- Add `EVALUATION_METRICS_RECORDS` for reviewed training examples only if
  evaluation and fine-tuning are accepted into the data-model scope. Its
  incident reference, status lifecycle, and label semantics still need to be
  specified.

The organization-access rule is a requirement in this lab, not a claim that the
ER diagram alone enforces authorization. The implementation must apply it
through the user-to-organization and incident-to-stream relationships on every
interface.

## 5. Out of scope

- Changing the `lab-1` ER model as part of this requirements-only lab. The
  schema additions above remain proposals pending a separate model decision.
- Defining video transport, incident-detection accuracy, model-training
  algorithms, notification delivery guarantees, or a full UI design.
- Defining analysis over multiple sources in one request. UC-02 analyzes one
  selected stream at a time.

## 6. Decisions and defense

The boundary for UC-02 is one analyst request for one stream and one
start-inclusive/end-exclusive UTC interval. Validation, organization
authorization, and the empty-result outcome are alternate outcomes of that

Non-functional requirements, including response-time limits, capacity,
authorization, graceful shutdown, browser support, and interface language, are
specified separately in [NFR.md](./requirements/NFR.md).
