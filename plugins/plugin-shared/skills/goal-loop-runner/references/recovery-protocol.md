# Durable checkpoints and recovery

At setup establish the recovery entry. For any existing work, complete the recovery sequence before substantive action.

## Checkpoints

Keep the goal identity and exact paths in handoffs and available caller metadata, together with revisions, capture cursor, unresolved requirement and operation IDs and next action. Do not assume a native custom field. Keep decisions and evidence inline until detail merits a separate file. Index external records by path, revision and ID or heading.

Record the current step and recovery links before long operations. Do not wait for a predicted compaction. Save amendments, consequential decisions, results and blockers as they occur. Write artifacts and supporting records first, then update `STATE.md` with their revisions. For fragile overwrites, use a temporary sibling and replace on success. Reconcile interrupted checkpoints file by file against the last verified baseline. Checkpoints cannot undo external effects.

Before a consequential external write, save the authorized target, action and operation ID as `in_flight`. Record the observed result and remote ID afterward. Treat missing results, timeouts and interruptions as `uncertain`. Check the actual target read-only before another mutation. A pending or empty lookup is inconclusive. Retry only after confirming the original ended without effect or that the service guarantees safe replay with the same idempotency key. Otherwise retain uncertainty and continue independent work. Honor existing non-overlap leases.

Keep private records outside public or auto-published material. Store only protected credential references and purposes. Omit unnecessary personal data.

## Recovery sequence

Use at setup with prior work, resume, compaction, scheduled jobs and handoff.

1. Match objective, identity, workspace and native Goal to the state entry and project instructions. If the path is lost, match records in the known workspace by identity. Folder age proves nothing. Check supporting revisions and flag gaps.
2. Read all of the requirements ledger and its amendment history, including deferred, superseded and withdrawn items, in chunks if needed. Reconcile all newer input and advance the capture cursor. Restore effective decisions separately from assumptions. Summaries cannot prove coverage.
3. Inspect artifacts, diffs and relevant remote state. Preserve unrelated and user edits. Reconcile unfinished writes. Recheck live process readiness, account identity, remaining limits and deadlines. Distinguish implementation, verification, publication and deployment.
4. Reconstruct gaps from authoritative sources. Ask only for unrecoverable material choices or authority. Invalidate evidence only for affected revisions, scope, dependencies or conditions. Compaction alone warrants no repeated research, tests or writes.
5. Rebuild the round packet by ID from the contract, ledger revision and cursor, all unresolved and targeted requirements, amendments, workspace and target revision, accepted evidence, decisions, failures, dependencies, unresolved operations and next gate. Save drift and gaps. Continue authorized work.

## Ordinary rounds

Read current state, changed ledger items and dependencies. Resolve revision mismatches or uncertain coverage against the authoritative records. Compact the working view when history obscures the next decision. Archive detailed attempts and logs behind stable links, retaining decisions and their rationale, evidence, exclusions, retry conditions and the next action. Preserve the full ledger, history and completion audit.
