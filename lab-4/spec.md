# Lab 4 — UC-03.2 Fine-tuning Process

## Process

**Start:** a model reviewer requests fine-tuning.
**End:** either the training job is
`completed`, or the request is rejected with `409`

## Roles

| Role (swimlane) | Responsibility |
|---|---|
| Client (Model reviewer) | Requests fine-tuning and sees the result. |
| Interface | Sends `POST /fine-tuning` and shows the response. |
| API Gateway | Routes the request and maps the result to `202` or `409`. |
| Fine-tuning Service | Selects reviewed records, labels them, creates and launches the job. |
| EVALUATION_METRICS_RECORDS | Returns the organization's reviewed records. |
| Database | Stores the job, dataset, progress and status. |
| Job Orchestrator | Accepts the launch and starts the Training Runner. |
| Training Runner | Trains, reports progress, saves the model and completes the job. |
| Model Registry | Stores the model and returns its version. |

## Steps

1. The Client requests fine-tuning. The Interface sends `POST /fine-tuning`, and
   the API calls `startFineTuning(orgId)`.
2. The Service sends `findReviewed(orgId)` and receives the reviewed records.
3. For each record: `TP`/`FN` → `fight`, `TN`/`FP` → `no-fight`, `NULL` → skip.
4. If the labelled dataset is empty, the Service returns "nothing to train". The
   API sends `409 Conflict`, and the Client sees "no eligible instances".
5. Otherwise, the Service inserts a queued job with its dataset and receives
   `jobId`. It then sends `launchRunner(jobId)` and receives `accepted`.
6. The API sends `202 Accepted (jobId)`, and the Client sees "fine-tuning
   started".
7. The Orchestrator sends an asynchronous `start(jobId)` and ends without
   waiting.
8. The Runner loads the labelled instances. A **fork** then runs two branches
   in parallel: training epochs, and one-way progress updates. The **join**
   waits for both branches to finish.
9. The Runner saves the model and receives a version. It then sets the job
   status to `completed` and receives `ok`.

| Step | Role | Action and outcome |
|---|---|---|
| 1 | Client / Interface | The Client requests fine-tuning; the Interface sends `POST /fine-tuning`. |
| 2 | API Gateway | Calls `startFineTuning(orgId)` in the Fine-tuning Service. |
| 3 | Fine-tuning Service / Evaluation Metrics | Requests reviewed records for the organization and receives the records. |
| 4 | Fine-tuning Service | Iterates through the reviewed records: `TP`/`FN` map to `fight`, `TN`/`FP` map to `no-fight`, and `NULL` is skipped. |
| 5a | Fine-tuning Service / API / Interface | If there are no labeled records, returns `409 Conflict`; the Interface shows “no eligible instances.” No job or runner is created. |
| 5b | Fine-tuning Service / Database | If at least one labeled record exists, creates a queued job and dataset and receives `jobId`. |
| 6 | Fine-tuning Service / Job Orchestrator | Requests `launchRunner(jobId)` and waits for acceptance. |
| 7 | API Gateway / Interface / Client | After launch acceptance, returns `202 Accepted (jobId)` to the Client and shows that fine-tuning started. |
| 8 | Job Orchestrator / Training Runner | After the Client response, the Orchestrator asynchronously sends `start(jobId)`; the Runner loads the labeled instances. |
| 9 | Training Runner / Database | Training epochs and progress reporting run in parallel. Each progress update is a one-way database update in the source Sequence diagram. |
| 10 | Training Runner / Model Registry / Database | After both parallel branches finish, saves the fine-tuned model, receives its version, marks the job completed, and receives `ok`. |

### Branches

The branch condition is explicit: a record is labeled only for `TP`, `FN`, `TN`,
or `FP`; `NULL` is skipped. The second decision rejects the request when the
resulting labeled set is empty. In the successful path, the Client receives
`202` before the Orchestrator starts the Runner, matching the ordering in the
Lab 3 Sequence diagram. Training and progress reporting fork after the training
data is loaded and join before saving the model.

### Message senders, receivers, and missing responses

The source UC and Sequence define the success and rejection messages, but do
not specify timeout, retry, or compensation rules. For request/reply messages,
the caller cannot continue when the reply is absent; the table records the
resulting blocked or ambiguous outcome. It does not silently add an automatic
retry. A retry after an ambiguous write or launch requires an idempotency and
reconciliation rule. The asynchronous `start(jobId)` and progress update are
one-way in Sequence: no reply is expected, so delivery failure is not detected
by the modeled process.

| Message | Sender → receiver | If no response / acknowledgment |
|---|---|---|
| Request fine-tuning | Client → Interface | The Client receives no result; request timeout behavior is unspecified. |
| `POST /fine-tuning` | Interface → API Gateway | The Interface must not report success without a response; timeout and outcome reconciliation are unspecified. |
| `startFineTuning(orgId)` | API Gateway → Fine-tuning Service | The API cannot determine the result; timeout/error mapping is unspecified. |
| `findReviewed(orgId)` | Fine-tuning Service → Evaluation Metrics | The Service cannot build the labeled set and must not create a job; timeout/retry behavior is unspecified. |
| Reviewed records | Evaluation Metrics → Fine-tuning Service | Processing stops before label classification; timeout behavior is unspecified. |
| Label mapping (`fight`, `no-fight`, or skip) | Fine-tuning Service → Fine-tuning Service | Local processing; no inter-service reply exists. |
| `INSERT` training job and dataset | Fine-tuning Service → Database | Do not launch without a confirmed `jobId`; whether the write committed is ambiguous and needs reconciliation. |
| `jobId` | Database → Fine-tuning Service | The Service cannot launch or return a job reference; a queued orphan may exist if the write committed. |
| `launchRunner(jobId)` | Fine-tuning Service → Job Orchestrator | The Service cannot confirm acceptance; timeout and job reconciliation are unspecified. |
| Accepted | Job Orchestrator → Fine-tuning Service | A lost reply leaves launch status ambiguous; the Service must not treat it as confirmed. |
| `nothing to train` | Fine-tuning Service → API Gateway | The API cannot form the rejection response; timeout behavior is unspecified. |
| `202 Accepted (jobId)` or `409 Conflict` | Fine-tuning Service → API Gateway | The API cannot return a result; timeout/error mapping is unspecified. |
| `202 Accepted` or `409 Conflict` | API Gateway → Interface | The Interface cannot show the expected result; the request outcome may be ambiguous. |
| Fine-tuning started or no eligible instances | Interface → Client | The Client receives no confirmation or rejection explanation; delivery behavior is unspecified. |
| `start(jobId)` (asynchronous) | Job Orchestrator → Training Runner | No reply is expected; failure to start is not detected or reconciled in the modeled process. |
| Load labeled instances | Training Runner → Database | Without records, training cannot proceed; failure/status handling is unspecified. |
| Training instances | Database → Training Runner | Without the result, training cannot proceed; failure/status handling is unspecified. |
| Train on labeled instances (each epoch) | Training Runner → Training Runner | Local operation; no inter-service reply exists. |
| `UPDATE job progress` (one-way) | Training Runner → Database | No acknowledgment is modeled; failed writes are invisible and progress may be stale. |
| Save fine-tuned model | Training Runner → Model Registry | Without the model version, completion cannot be confirmed; retry/failure handling is unspecified. |
| Model version | Model Registry → Training Runner | Without confirmation, the Runner cannot reliably mark the job complete; save outcome may be ambiguous. |
| `UPDATE job status = completed` | Training Runner → Database | Without confirmation, persisted job status is uncertain; retry/idempotency handling is unspecified. |
| `ok` | Database → Training Runner | Without acknowledgment, completion is uncertain to the Runner; reconciliation is unspecified. |

## Audit

### Transition completeness and reachability

- Both outcomes of each decision are labeled: `TP`/`FN`, `TN`/`FP`, `NULL`;
  another record / no more records; and labeled set empty / non-empty.
- All processing nodes are reachable from `Start`. The `409` path terminates
  without creating a job; the success path reaches job creation, client
  acknowledgment, runner start, training, and job completion.
- The record loop returns to the next-record decision for each mapping and for
  skipped `NULL` metrics. The training-epoch loop exits when no further epoch
  remains. The progress loop exits when training is no longer running.
- Training and progress are parallel branches. Both reach the join exactly
  once; model saving is reachable only after both branches finish.
- No infinite loop is required: record iteration is bounded by the returned
  record set, epochs by the configured training run, and progress by training
  completion. The timeout/failure transitions are absent from UC/Sequence and
  remain an explicit gap, not an invented path in the diagram.

### Condition correctness

- `TP` and `FN` map to `fight`; `TN` and `FP` map to `no-fight`, matching UC
  and Sequence.
- `NULL` is skipped; thus it cannot make the labeled set non-empty.
- `Any labeled records?` is evaluated after the entire reviewed-record loop.
  Exactly zero labels follows `409`; one or more labels follow job creation.
- The success notification follows Orchestrator acceptance, not merely job
  insertion. The asynchronous runner message follows the Client response as
  ordered in Sequence.

### UC / Sequence comparison and top three discrepancies

- The initial activity omitted the `findReviewed(orgId)` request and reviewed-record response present in Sequence.
- The initial activity forked the client response and runner start, while Sequence returns `202` to the Client before its asynchronous `start(jobId)`.
- UC describes the label mapping and high-level train/save outcome, while Sequence adds progress updates, model-version return, and persisted `completed` status. Neither source defines timeout/retry/failure behavior for absent responses or failed asynchronous start.

The activity includes the selection messages and success/rejection outcomes
from UC-03.2 and Sequence. Internal label mapping, epoch iteration, and
parallel progress are activity details, not additional external sequence
messages.

## Chosen form and rationale

The process will be modelled as a **Mermaid activity diagram**:

- It has nine participants. Swimlanes show who performs each step.
- It has a record loop, three-way branching, and the parallel branches of
  training and progress reporting. These are suitable activity concepts:
  decision/merge and fork/join