# Goal loop state

Fill applicable fields only. Use IDs and exact references for details already in the ledger or a linked record.

## Recovery entry

- Goal and conversation or job identity, opened workspace, exact state path
- Checkpoint revision, timestamp and zone, supporting paths and revisions
- Last recovery, observed drift, gaps and outstanding questions

## Contract

- Outcome and done condition, verification and objective gate
- Constraints, authority, approvals and user limits on attempts, time, cost and tokens
- Next experiment, stop condition, minimum unblock and evidence
- Review decision (`proceed`, `proceed with stated assumptions` or `clarification required`)

## Requirements checkpoint

- Ledger path, revision, message cursor, coverage gaps, last full read and audit
- Binding, unresolved and changed IDs, amendment links, assumptions and pending decisions

## Decisions, artifacts and evidence

- Workspace and target, cwd, worktree, branch, baseline and current revision, prior user changes and uncommitted diff
- Artifact ID, requirement IDs, exact location, revision, stage and evidence IDs
- Decision ID, affected IDs, choice, rationale, source and agent or user provenance, rejected alternatives that matter, supersession and reconsideration condition
- Evidence ID, affected IDs, check or URL, environment, result and time, tested revision and scope, untested parts, durable reference and invalidation conditions
- Failure ID, affected IDs, attempt and cwd, observed error, proven exclusions, hypothesis and retry condition

## Current round packet

- Contract and ledger revisions, targeted and unresolved IDs, relevant decisions and amendments
- Accepted checkpoint and evidence, in progress, untrusted or rejected, remaining work, blockers and unresolved operations
- Next action, dependencies, expected result, gate and remaining limits
- Iteration log per cycle with IDs, action, observed gate result and next decision
- Final audit revision and cursor, objective evidence, verified and unmet IDs, linked dispositions and completion decision

## When applicable

- Operations by ID and requirement, authorization, action, target, stage (prepared, in_flight, uncertain, confirmed, failed), remote ID or idempotency key, reconciliation check and result
- Runtime owners, handles, commands, cwd, configuration references, start times, ports, logs, readiness, account or browser identity checks, resource IDs and cleanup owner
- Follow-ups per [scheduling](scheduling.md) with window, timezone, stop condition, mechanism, environment, thread and Goal status, observed run evidence, job limits, timeout, lease and stale recovery, last inspected revision, notification IDs and cleanup owner. For an actual schedule include definition, schedule and job IDs, cadence, enabled state, next run and verified shutdown
- Alternatives, rubric scores, pass evidence and selection
- Candidate lessons, reuse evidence and promotion decision. For separately authorized prior-goal retrieval, record memory readiness, project and goal IDs, evolution revision, query excluding this goal, 3–5 distinct prior goal IDs and source revisions or shortfall, applicability, evidence freshness, decision and next check
