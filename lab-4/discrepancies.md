 1. Authorization missing. UC/US-04 requires an authorized model reviewer
    within the organization; Sequence UC-03.2 has no Auth Service call (unlike
    UC-03.1), so the activity has no 403 branch and orgId has no source.
 2. Trigger of async start(jobId). Sequence puts it after the 202 reaches the
    Client, but no message tells the Orchestrator to send it (it already replied
    accepted). Activity bridges it with control flow Client → Orchestrator,
    which is not a real message.
 3. No failure / no-response paths. neither UC nor Sequence defines what happens
    when jobId, accepted, model version or ok do not arrive, or training
    fails. The activity only has completed and 409 ends; a job can stay
    queued/running forever.