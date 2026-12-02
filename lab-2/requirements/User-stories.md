# User Stories

These stories express actor goals identified in the use cases. The primary
story and its acceptance outcomes are recorded in
[Gherkin.md](./Gherkin.md); functional requirements are derived from those
outcomes and linked in the [traceability matrix](./Traceability-Matrix.md).

## US-01 Analyze incidents by stream and period

**As an** incident analyst with `can_view_incidents`,<br>
**I want** to analyze incidents for one video stream and a selected period,<br>
**so that** I can review detections relevant to that source and time.

**Acceptance scenarios:** UC-02.1 through UC-02.4 cover matching incidents,
invalid periods, access to another organization's stream, and an empty result.
The privacy outcome is specified by NFR-03.

## US-02 View the latest incidents

**As an** incident analyst,<br>
**I want** to see a bounded list of the latest incidents,<br>
**so that** I can review recent detections without ambiguous ordering.

**Acceptance scenario:** UC-02a.1 returns at most 20 incidents ordered by
`created_at` descending, then `id` descending.

## US-03 Record DNN evaluation metrics

**As an** authorized model reviewer,<br>
**I want** to store an evaluation-metrics record with an initial status,<br>
**so that** it can be tracked for later review.

**Acceptance scenario:** UC-03.1. This story depends on the proposed
`EVALUATION_METRICS_RECORDS` extension documented in [EARS.md](./EARS.md).

## US-04 Fine-tune from reviewed evaluations

**As an** authorized model reviewer,<br>
**I want** fine-tuning to use reviewed evaluation records with determinable
labels,<br>
**so that** unlabelled examples do not enter training as if correctly labelled.

**Acceptance scenario:** UC-03.2. The required evaluation-record schema and
label lifecycle remain to be decided.

## US-05 Keep organization data private

**As an** organization user,<br>
**I want** incident access to be limited to my organization,<br>
**so that** another organization's incident data and counts are not exposed.

**Acceptance scenario:** UC-02.3; see NFR-03 in [NFR.md](./NFR.md).
