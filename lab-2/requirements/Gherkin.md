# Use Cases and Gherkin Scenarios

The primary use case is UC-02: analyze incidents by source and period. Its
boundaries and data-model terms are defined in [spec.md](../spec.md). The user
story is recorded here before its acceptance scenarios; functional requirements
are traced back to these scenarios in [EARS.md](./EARS.md).

## Feature UC-02: Analyze incidents by source and period

As an authorized incident analyst, I want to analyze incidents for one video
stream and a selected period so that I can review detections relevant to that
source and time.

### Scenario UC-02.1: Return matching incidents

**Given** an incident analyst has `can_view_incidents` permission<br>
**And** the selected video stream belongs to the analyst's organization<br>
**And** incidents exist for that stream both inside and outside the requested UTC period<br>
**When** the analyst requests analysis with `start < end`<br>
**Then** the system returns only incidents for the selected stream with `created_at >= start` and `created_at < end`<br>
**And** the response identifies the total number of matching incidents

### Scenario UC-02.2: Reject an invalid period

**Given** an incident analyst has `can_view_incidents` permission<br>
**When** the analyst submits a period with a missing endpoint or `start >= end`<br>
**Then** the system returns a period-validation error<br>
**And** the system returns no incident results

### Scenario UC-02.3: Deny a request for another organization's stream

**Given** an incident analyst belongs to organization A<br>
**And** the selected video stream belongs to organization B<br>
**When** the analyst requests incident analysis for that stream<br>
**Then** the system returns an access-denied response<br>
**And** the response contains no incidents or incident count

This scenario is verified by [NFR-03](./NFR.md#nfr-03-organization-data-isolation);
the privacy constraint is deliberately kept out of the EARS traceability matrix.

### Scenario UC-02.4: Return an empty result

**Given** an incident analyst has `can_view_incidents` permission<br>
**And** the selected video stream belongs to the analyst's organization<br>
**And** no incidents match the valid UTC period<br>
**When** the analyst requests analysis<br>
**Then** the system returns an empty collection<br>
**And** the total count is zero<br>
**And** the request is not reported as an error

## Supporting use cases

### Feature: System-level health behavior

#### Scenario SYS-01: Exit safely when a runner is stopped for restart

**Given** a data-stream runner is processing queues<br>
**When** the orchestrator sends a pod termination signal<br>
**Then** the runner stops accepting work, handles in-flight work within the
configured shutdown window, and exits safely

The measurable shutdown bound is specified by
[NFR-04](./NFR.md#nfr-04-graceful-runner-shutdown).

#### Scenario SYS-02: Isolate and recover a dead data-stream

**Given** a data-stream is being processed<br>
**When** the health monitor detects it as dead<br>
**Then** the system marks it as degraded and excludes it from processing<br>
**And** processing resumes after the stream is restarted<br>
**And** a new stream defaults to not degraded

### Feature UC-02a: View latest incidents

#### Scenario UC-02a.1: Return a bounded, deterministic latest-incidents list

**Given** an incident analyst has permission to view incidents<br>
**And** more than 20 incidents are available in the analyst's organization<br>
**When** the analyst requests the latest incidents<br>
**Then** the system returns at most 20 incidents<br>
**And** they are ordered by `created_at` descending, then `id` descending

### Feature UC-03: Record and use evaluation metrics

These scenarios depend on the proposed data-model extension documented in
[EARS.md](./EARS.md#proposed-data-model-extensions).

#### Scenario UC-03.1: Record evaluation metrics

**Given** an authorized user submits a DNN evaluation-metrics record<br>
**When** the request is accepted<br>
**Then** the system stores the record with its initial status

#### Scenario UC-03.2: Fine-tune from reviewed, labeled evaluations

**Given** reviewed evaluation records are stored<br>
**And** each usable record has a determinable correct label<br>
**When** an authorized user requests fine-tuning<br>
**Then** the system starts a runner using only those usable records<br>
**And** records with no determinable label are excluded
