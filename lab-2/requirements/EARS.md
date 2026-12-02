# Functional Requirements (EARS)

The functional requirements below are traced to acceptance scenarios in
[Gherkin.md](./Gherkin.md). Security, performance, capacity, compatibility,
language, and operational reliability requirements are specified separately
in [NFR.md](./NFR.md).

| ID | EARS pattern | Trigger / condition | System response |
|---|---|---|---|
| REQ-02 | Unwanted behavior | **WHEN** the health monitor detects a dead video stream | The system **SHALL** mark that stream as degraded and exclude it from processing until it is restarted. |
| REQ-03 | Event-driven | **WHEN** an authorized incident analyst requests analysis for a valid period and one video stream | The system **SHALL** return incidents for that stream whose `created_at` is in the requested start-inclusive, end-exclusive period. |
| REQ-04 | Event-driven | **WHEN** an authorized user submits a DNN evaluation-metrics record | The system **SHALL** create a record with its initial lifecycle status. |
| REQ-05 | Event-driven | **WHEN** an authorized user requests fine-tuning from reviewed evaluation records | The system **SHALL** start a runner that uses only reviewed instances with a determinable, correct label. |
| REQ-07 | Event-driven | **WHEN** an authorized incident analyst requests the latest incidents | The system **SHALL** return at most 20 incidents ordered by `created_at` descending and `id` descending. |
| REQ-08 | Unwanted behavior | **WHEN** an incident analyst submits a period with a missing endpoint or `start >= end` | The system **SHALL** reject the request with a validation error and return no incident results. |
| REQ-09 | State-driven | **IF** an authorized analysis request has a valid period but no incidents match its stream and period | The system **SHALL** return an empty result with a total count of zero, not an error. |

REQ-03 applies to both successful analysis and the valid empty-result outcome.
REQ-08 supplements REQ-03 with the invalid-input outcome. The separate
organization-access constraint is NFR-03 and is intentionally not an EARS
requirement.

## Proposed data-model extensions

These are proposals, not attributes or entities present in
[`lab-1/er-data-model.mmd`](../../lab-1/er-data-model.mmd):

- `VIDEO_STREAMS.degraded BOOLEAN NOT NULL DEFAULT FALSE`, if degraded state is
  to be persisted.
- `EVALUATION_METRICS_RECORDS`, if DNN evaluation and fine-tuning are accepted
  into the data-model scope. Define its incident foreign key, status lifecycle,
  and label semantics before implementation. A candidate metric domain is
  nullable `FP`, `TP`, `TN`, or `FN`.

The [traceability matrix](./Traceability-Matrix.md) maps functional
requirements to stories and scenarios. NFR verification links are kept in
[NFR.md](./NFR.md), not mixed into that matrix.
