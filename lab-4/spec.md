# Lab 4 — UC-03.2 Fine-tuning Process

## Process

**Start:** a model reviewer requests fine-tuning.
**End:** either the training job is
`completed`, or the request is rejected with `403` (not authorized) or `409`
(nothing to train)

## Roles

| Role (swimlane) | Responsibility |
|---|---|
| Client (Model reviewer) | Requests fine-tuning and sees the result. |
| Interface | Sends `POST /fine-tuning` and shows the response. |
| API Gateway | Authorizes the request, routes it, and maps the result to `202`, `403` or `409`. |
| Auth Service | Checks that the user is an authorized model reviewer in the organization and returns its `orgId`. |
| Fine-tuning Service | Selects reviewed records, labels them, creates and launches the job. |
| EVALUATION_METRICS_RECORDS | Returns the organization's reviewed records. |
| Database | Stores the job, dataset, progress and status. |
| Job Orchestrator | Accepts the launch and starts the Training Runner. |
| Training Runner | Trains, reports progress, saves the model and completes the job. |
| Model Registry | Stores the model and returns its version. |

## Steps

1. The Client requests fine-tuning. The Interface sends `POST /fine-tuning`.
2. The API sends `authorize(user, organization)` to the Auth Service. On `deny`
   it sends `403 Forbidden`, and the Client sees "access denied". On
   `allow(orgId)` it calls `startFineTuning(orgId)` with the `orgId` from the
   Auth Service.
3. The Service sends `findReviewed(orgId)` and receives the reviewed records.
4. For each record: `TP`/`FN` → `fight`, `TN`/`FP` → `no-fight`, `NULL` → skip.
5. If the labelled dataset is empty, the Service returns "nothing to train". The
   API sends `409 Conflict`, and the Client sees "no eligible instances".
6. Otherwise, the Service inserts a queued job with its dataset and receives
   `jobId`. It then sends `launchRunner(jobId)` and receives `accepted`.
7. The API sends `202 Accepted (jobId)`, and the Client sees "fine-tuning
   started".
8. Right after replying `accepted`, the Orchestrator itself sends an
   asynchronous `start(jobId)` and ends without waiting. This runs
   concurrently with the `202` of step 7 reaching the Client; the Client's
   flow ends after it sees "fine-tuning started".
9. The Runner loads the labelled instances. A **fork** then runs two branches
   in parallel: training epochs, and one-way progress updates. The **join**
   waits for both branches to finish.
10. The Runner saves the model and receives a version. It then sets the job
    status to `completed` and receives `ok`.

## Messages

On the diagram, a message is a `SEND` node (send signal) and an `ACCEPT` node
(accept event), joined by a dashed arrow.

| # | Message | Sender → Receiver | Type | What happens next |
|---|---|---|---|---|
| 1 | request fine-tuning | Client → Interface | request | The Interface sends `POST /fine-tuning`. |
| 2 | `POST /fine-tuning` | Interface → API Gateway | request/reply | The Interface waits for `202`, `403` or `409`. |
| 2a | `authorize(user, organization)` / `allow(orgId)` \| `deny` | API Gateway ↔ Auth Service | request/reply | `deny` leads to `403`; `allow(orgId)` gives the `orgId` for message 3. |
| 3 | `startFineTuning(orgId)` | API Gateway → Fine-tuning Service | request/reply | The API waits for the service result. |
| 4 | `findReviewed(orgId)` / reviewed records | Fine-tuning Service ↔ EVALUATION_METRICS_RECORDS | request/reply | After the reply, the record loop starts. |
| 5 | `INSERT` job / `jobId` | Fine-tuning Service ↔ Database | request/reply | After `jobId` arrives, the job is launched. |
| 6 | `launchRunner(jobId)` / `accepted` | Fine-tuning Service ↔ Job Orchestrator | request/reply | `accepted` leads to `202`; after sending it, the Orchestrator sends message 9. |
| 7 | nothing to train / `202 Accepted (jobId)` | Fine-tuning Service → API Gateway | reply | The API maps it to `409` or `202`. |
| 8 | `403 Forbidden` / `409 Conflict` / `202 Accepted (jobId)` | API Gateway → Interface | reply | The Interface shows the result to the Client. |
| 9 | `start(jobId)` | Job Orchestrator → Training Runner | async | Sent by the Orchestrator after its `accepted` reply (its own control flow, not triggered by the Client). The Orchestrator ends without waiting, and the Runner starts. |
| 10 | load labelled instances / instances | Training Runner ↔ Database | request/reply | After the reply, the fork starts. |
| 11 | `UPDATE job progress` | Training Runner → Database | one-way | No reply: the progress loop continues. |
| 12 | save fine-tuned model / model version | Training Runner ↔ Model Registry | request/reply | After the version arrives, the job is completed. |
| 13 | `UPDATE job status = completed` / `ok` | Training Runner ↔ Database | request/reply | After `ok`, the process ends. |

## Branches

| Decision | Lane | Outcomes |
|---|---|---|
| Authorized? | API Gateway | `allow(orgId)` → `startFineTuning(orgId)`; `deny` → `403 Forbidden` |
| Another reviewed record? | Fine-tuning Service | yes → check the metric; no → check the dataset |
| Metric value? | Fine-tuning Service | `TP`/`FN` → `fight`; `TN`/`FP` → `no-fight`; `NULL` → skip; each outcome returns to the loop |
| Labelled dataset empty? | Fine-tuning Service | yes → nothing to train (`409`); no → `INSERT` job |
| Result? | API Gateway | nothing to train → `409 Conflict`; `jobId` → `202 Accepted` |
| Status? | Interface | `403` → "access denied", then end; `409` → "no eligible instances", then end; `202` → "fine-tuning started", then the Client's flow ends |
| Another epoch? | Training Runner | yes → train one epoch; no → training finished → join |
| Training still running? | Training Runner | yes → next progress update; no → join |

## Chosen form and rationale

The process will be modelled as a **Mermaid activity diagram**:

- It has ten participants. Swimlanes show who performs each step.
- It has a record loop, three-way branching, and the parallel branches of
  training and progress reporting. These are suitable activity concepts:
  decision/merge and fork/join