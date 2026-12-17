# ticket-007: curllm central metadata enrollment

Status: IN_PROGRESS / PUBLICATION

Allocated by [issue #7](https://github.com/semcod/.github/issues/7). Owner: claude2-curllm-metadata-20261217. Workstream: org-sync.

SESSION_EXECUTION_AUTHORIZATION: the user asked to continue the outstanding work, which includes the failing curllm metadata trigger.

Bounded scope: admit only autogrammar/curllm. The existing nlp2cmd enrollment test now covers both targets: dispatch, schedule and manual routing with full identity, and metadata-only foreign execution. The [canonical operator document](../../docs/information/org-metadata-sync.md) moves to version 4. The existing autogrammar org configuration already covers curllm. Homepage, Pages, profile and existing topics are preserved.

Cause: the curllm `Trigger org metadata sync` workflow fails with "Parameter token or opts.auth is required" ([run 49918649920](https://github.com/autogrammar/curllm/actions/runs/49918649920)), because autogrammar/curllm has no ORG_SYNC_PAT and dispatches across organizations.

Acceptance: the coordinator unit suite and the exact-head protected review pass. Then the central target-only dry-run, apply and API readback succeed before a separate curllm ticket retires the consumer trigger. Do not copy credentials or widen the allowlist to the whole organization.

Validation: 20 coordinator unit tests passed. Without the curllm entry the enrollment test fails for exactly that target. The diff whitespace check passed.
