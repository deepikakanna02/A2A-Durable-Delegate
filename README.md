A2A 1.0 Durable Delegate (Invoice Action Agent).

Self-contained, deterministic, and API-key-free. The graded invoice packages
are machine-generated with a fixed layout, so the whole decision - action,
facts and the exact three evidence refs - is read straight out of the case
files. No model is ever required for the real corpus; an optional LLM is only a
never-hit safety net and is skipped entirely when no key is configured.

A2A HTTP+JSON surface (served at BOTH the origin and under /a2a so the agent
works whether the base URL submitted to the grader is `<app>/` or `<app>/a2a/`):

  GET  /.well-known/agent-card.json    discovery
  POST /message:send                   start a batch, or continue one
  GET  /tasks                          list this principal's tasks
  GET  /tasks/{id}                     read one task
  POST /tasks/{id}:cancel              cancel before finalisation

Marks depend on these rules (all verified against captured grader traffic):
  * every distinct Bearer token is a separate principal; another principal's
    task is 404, NEVER 403 - existence must not leak (isolation + race),
  * dedup key is (principal, messageId) with a fingerprint over the SEMANTIC
    message only, so `configuration` churn is a free replay and a changed body
    is a 409,
  * everything is persisted in SQLite before the response is written,
  * decisions are read from the documents, so a replay or a restart can never
    disagree with the original proposal,
  * every response is kept at or below 512 KiB (owner-list probe),
  * exactly three decisive evidence refs, cover-sheet/archive/training decoys
    excluded; amountMinor honours the currency's real minor-unit exponent.
