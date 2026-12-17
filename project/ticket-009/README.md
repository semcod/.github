# ticket-009: enroll 20 more Autogrammar repositories in central metadata sync

Status: IN_PROGRESS / PUBLICATION

Allocated by [issue #9](https://github.com/semcod/.github/issues/9) for Planfile PLF-001. Owner: claude2-autogrammar-metadata-20261217. Workstream: org-sync.

SESSION_EXECUTION_AUTHORIZATION: the user asked to create tickets for observed defects and work on them.

Cause: the `Trigger org metadata sync` workflow of these 20 public repositories failed on its last run with "Parameter token or opts.auth is required", as it did in curllm (#7) and nlp2cmd (#5): codot, cql, dbos, doql, env2llm, gillm, hillm, intract, iterun, nexu, nlp2dsl, nlp2env, nlp2uri, oql, redsl, sumd, testql, tillm, vql, weboql.

Scope: add them to the closed managed list. The full-identity routing test now checks every managed Autogrammar target (26), and the [canonical operator document](../../docs/information/org-metadata-sync.md) moves to version 5. The private autogrammar/text2dsl stays out until the coordinator's access to private targets is verified.

Acceptance: the coordinator unit suite and exact-head protected review pass. Then a per-target dry-run, apply and API readback succeed before each consumer trigger is retired in its own ticket.
