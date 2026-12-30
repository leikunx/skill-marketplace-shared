---
name: goal-loop-runner
description: "Advance a long-running Goal or authorized follow-up in this Codex chat using native continuation, durable requirements and verified results."
---

# Goal Loop Runner

For inspection, explanation or skill edits alone, start no Goal or monitor. Apply the workflow below only to progress the user requests.

## Establish scope

Before the first update, follow [contract review](references/contract-preflight.md) if the outcome, proof, constraints, authority, next action or stop condition is materially unclear. Assume speech-to-text, repair obvious slips and infer routine details. Record confirmed corrections. For a stated absence, read [scheduling](references/scheduling.md) and [unattended handoff](references/unattended-handoff.md) before preflight.

In the first update, before Goal creation or substantive action, cover the observable outcome and done condition, objective verification, constraints, authorized scope, smallest useful experiment, and evidence or input needed if blocked. Use natural wording. Resolve material ambiguity first.

Check native capability and status. Preserve an active Goal. Otherwise create one when the contract is clear. Default to native automatic continuation in this chat with host defaults. Never continue through another agent, fork, session, standalone chat, extra terminal, `codex exec`, external scheduler or polling wrapper. Report missing controls. A saved Goal proves neither a fixed interval nor an automatic run. Preserve separately authorized validation.

## Keep the objective recoverable

Honor explicit paths or mandatory project storage. Otherwise use `<opened-workspace>/.codex/goals/<goal-slug>/` for local records, including fallback if private memory is unavailable. Fix the root at setup across cwd and worktree changes. Ask if unknown. Never default to user-level storage or reuse another objective's records.

Read [checkpoint and recovery rules](references/recovery-protocol.md) at setup, resume, compaction, scheduled runs and handoff. Create [STATE.md](references/state-template.md) and [REQUIREMENTS.md](references/requirements-template.md) together. Capture all available goal-related input, limits and approvals. Skills and history grant no extra authority.

Check state, project instructions and ledger revisions each round. Reconcile new messages before dependent work and turn end. Keep stable IDs, exact requirements, sources and linked amendments. Separate assumptions and unanswered questions. Silence confirms nothing. Reopen only affected checks and never drop scope to claim completion.

## Make progress

Choose the method and size of each bounded experiment around an observable improvement. Link it to requirement IDs and check the actual deliverable against the original gate. For complex or consequential work use an authorized verifier or a separate read-only pass. Keep partial, interrupted or unsupported results untrusted. Preserve the accepted baseline.

Save material findings, decisions and failures, and checkpoint before handoff or turn end. Persist consequential write intent before dispatch and reconcile uncertain effects before retry. Reuse evidence valid for the revision, scope and conditions. After failure, record evidence, hypothesis and retry condition. Try a materially different safe action and recheck. Continue while authorized, evidence-backed improvements remain.

Prefer one independently checked implementation. Compare alternatives when requested or justified by a real quality tradeoff. Respect user limits, apply the same baseline, rubric and gates, and select the highest-scoring passing result.

## Finish

- **Complete** only after rereading and auditing the entire ledger and history against the final deliverable. Every binding requirement needs `verified` checks and fresh evidence. Save the audit in the ledger and coverage in state. Retain change and source links for superseded, withdrawn and user-deferred items.
- **Blocked** requires an external prerequisite, no useful independent work and the host's consecutive-turn threshold. Report attempts, evidence, minimum unblock and any independent schedule. Keep Goal, job and schedule status separate. Blocking changes no schedule. Never reset the audit or invent progress.
- Honor user stops, changes and host limits. Escalate missing authority, credentials, risky actions or human decisions promptly. Continue independent safe work where permitted. At budget limits finish the best verifiable work and report unmet gates.

## Conditional procedures

Read each relevant procedure before acting.

- [Scheduling](references/scheduling.md) for later checks, recurrence or windows, including at contract and handoff.
- [Browser tests, automation and account checks](references/browser-automation.md) with `$ego-browser` by default.
- [Starting or recovering owned processes](references/managed-processes.md).
- [Work IQ messages](references/company-workiq-messages.md) only for company Teams work.

## Evolution Contract

Keep task outcomes in goal state. Follow [skill evolution](references/skill-evolution.md) for material failures, recoveries or skill changes. Keep proposals provisional until later work proves improvement or a stable safety or operational invariant applies. Log self-update triggers, changes, evidence, scope and rollback in the task log and [evolution log](references/evolution-log.md). Validate before reuse. Stay within authority and scope.
