# Non-Functional Requirements

These quality constraints are separate from the functional EARS requirements.
Their verification links are intentionally kept separate from
[Traceability-Matrix.md](./Traceability-Matrix.md).

| ID | Quality attribute | Requirement and measurable acceptance boundary |
|---|---|---|
| NFR-01 | Performance | With a database containing up to 10,000 incident records and 50 concurrent authenticated users, 95% of valid incident-analysis requests SHALL return the first page within 2 seconds, measured from request receipt to response. The default page size SHALL be 50 incidents and the maximum page size SHALL be 100. |
| NFR-02 | Capacity | The service SHALL support 50 concurrent authenticated users. When this limit is exceeded, it SHALL reject excess requests with a retryable overload response (HTTP 503 with `Retry-After` for REST; an equivalent visible retry message for other interfaces), rather than return partial or success-shaped results. |
| NFR-03 | Organization data isolation | On every interface, a user SHALL access incident data only when the user and the incident's source stream belong to the same organization. A cross-organization request SHALL return HTTP 403 on REST (or an equivalent access-denied result elsewhere) and SHALL reveal neither incident records nor their count. |
| NFR-04 | Graceful runner shutdown | On receipt of a pod termination signal, a runner SHALL stop accepting new queue work within 5 seconds, finish or safely release in-flight work within 25 seconds, and exit within 30 seconds. The pod termination grace period SHALL be at least 30 seconds. |
| NFR-05 | Browser compatibility | The Web UI SHALL support the two latest stable releases of Chrome, Firefox, Edge, and Safari at the time of each release. |
| NFR-06 | Interface language | All user-visible text in the Web UI and CLI, plus REST error messages, validation errors, access-denied messages, and overload messages, SHALL be in English. |

## Verification links

- NFR-01: load-test UC-02.1 with the stated database size and concurrency;
  verify the p95 bound and the 50/100-item pagination limits.
- NFR-02: test the 50-user limit and confirm excess requests are explicitly
  retryable, with no partial result.
- NFR-03: verify UC-02.3, including that neither records nor count are exposed.
- NFR-04: terminate the runner while idle and while processing work; measure
  stop-accepting, in-flight handling, and process-exit times.
- NFR-05: run the same incident-analysis and validation flows in each supported
  browser version.
- NFR-06: inspect every user-visible message for English text.
