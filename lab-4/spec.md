# Lab 4 — UC-03.2 Activity Specification and Audit

## Selected form

This lab models **UC-03.2, “Fine-tune from reviewed evaluation metrics,”** from
Lab 2 / Lab 3. It uses a Mermaid **activity diagram** in
[UC-03.2-activity.mmd](./UC-03.2-activity.mmd).

An activity diagram fits this use case because it is a workflow across several
roles, with data-dependent decisions, a rejection path, an asynchronous job
launch, and parallel training work that must join before model saving.
A state machine would emphasize job states rather than the cross-role process.

## Process

| Step | Role | Action and outcome |
|---|---|---|
| 1 | Client / Interface | The Client requests fine-tuning; the Interface sends `POST /fine-tuning`. |
| 2 | API Gateway | Calls `startFineTuning(orgId)` in the Fine-tuning Service. |
| 3 | Fine-tuning Service / Evaluation Metrics | Requests reviewed records for the organization and receives the records. |
| 4 | Fine-tuning Service | Iterates through the reviewed records: `TP`/`FN` map to `fight`, `TN`/`FP` map to `no-fight`, and `NULL` is skipped. |
| 5a | Fine-tuning Service / API / Interface | If there are no labeled records, returns `409 Conflict`; the Interface shows “no eligible instances.” No job or runner is created. |
| 5b | Fine-tuning Service / Database | If at least one labeled record exists, creates a queued job and dataset and receives `jobId`. |
| 6 | Fine-tuning Service / Job Orchestrator | Requests `launchRunner(jobId)` and waits for acceptance. |
| 7 | Fine-tuning Service / Job Orchestrator | After launch acceptance, the activity forks the client response and asynchronous runner-start paths. |
| 8 | API Gateway / Interface / Client; Job Orchestrator / Training Runner | One path returns `202 Accepted (jobId)` to the Client; the other sends `start(jobId)` and the Runner loads the labeled instances. |
| 9 | Training Runner / Database | Training epochs and progress reporting run in parallel. Each progress update is a one-way database update in the source Sequence diagram. |
| 10 | Training Runner / Model Registry / Database | After both parallel branches finish, saves the fine-tuned model, receives its version, marks the job completed, and receives `ok`. |

### Branches

The branch condition is explicit: a record is labeled only for `TP`, `FN`, `TN`,
or `FP`; `NULL` is skipped. The second decision rejects the request when the
resulting labeled set is empty. In the successful path, the current activity
forks after launch acceptance; the client-response and runner-start paths are
independent. Training and progress reporting also fork after the training data
is loaded and join before saving the model.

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
- The activity forks the client response and runner start, while Sequence returns `202` to the Client before its asynchronous `start(jobId)`.
- UC describes the label mapping and high-level train/save outcome, while Sequence adds progress updates, model-version return, and persisted `completed` status. Neither source defines timeout/retry/failure behavior for absent responses or failed asynchronous start.

The activity includes the selection messages and success/rejection outcomes
from UC-03.2 and Sequence. Internal label mapping, epoch iteration, and
parallel progress are activity details, not additional external sequence
messages.
