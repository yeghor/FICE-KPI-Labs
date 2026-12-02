# Traceability Matrix

The matrix traces **functional EARS requirements** to actor goals and
acceptance scenarios. Non-functional constraints are verified separately in
[NFR.md](./NFR.md); NFR-03 is linked directly to UC-02.3 there.

| EARS requirement | User story / goal | Gherkin scenario(s) | Coverage |
|---|---|---|---|
| REQ-02 | System behavior (no actor goal) | SYS-02 | Covered |
| REQ-03 | US-01 — analyze by stream and period | UC-02.1, UC-02.4 | Covered: valid matching and empty results |
| REQ-04 | US-03 — record evaluation metrics | UC-03.1 | Covered; depends on proposed schema extension |
| REQ-05 | US-04 — fine-tune from reviewed evaluations | UC-03.2 | Covered; depends on proposed schema extension |
| REQ-07 | US-02 — view the latest incidents | UC-02a.1 | Covered |
| REQ-08 | US-01 — analyze by stream and period | UC-02.2 | Covered |
| REQ-09 | US-01 — analyze by stream and period | UC-02.4 | Covered |

This is many-to-many rather than diagonal: REQ-03 covers both UC-02.1 and
UC-02.4, while UC-02.4 verifies both REQ-03 and REQ-09. UC-02.2 also exercises
the analysis request boundary while verifying REQ-08.

## Separate NFR verification

UC-02.1's authorization and performance constraints are verified against
NFR-01 and NFR-03; UC-02.3 is verified against NFR-03. These quality
requirements are not EARS rows and are therefore not duplicated in this
matrix. The safe-shutdown scenario SYS-01 is verified against NFR-04.

## Out of scope

- UC-02 does not analyze multiple streams in one request.
- Notification delivery, retry guarantees, and destination management are not
  specified by these scenarios.
- The proposed schema changes for stream degradation and evaluation records
  are not part of the current `lab-1` ER baseline; their adoption is a separate
  model decision.
