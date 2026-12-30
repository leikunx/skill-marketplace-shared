# Evolution Log

## 2026-12-31 Prefer ego-browser for browser tests

- The user chose `$ego-browser` as the default. Apply that choice to Goal browser work, unattended handoffs and scheduled follow-ups in plugin-shared 0.1.32. Preserve explicit tool choices and live account checks.
- Verified both links to the browser guide and the scheduled workflow in ego lite. Revisit the affected instructions if the installed browser skill changes its entry point or recovery procedure.

## 2026-12-31 Simplify goal instructions and keep recovery checks

- Repeated setup guidance and fixed planning defaults prompted a user-approved revision.
- Consolidate the entry point, recovery protocol and state template. Let the agent choose when to condense the working view and how many alternatives to compare. Keep the full requirements ledger, authorization boundaries and completion audit.
- An inconclusive lookup after a timeout requires reconciliation. Retry only after confirmed termination without effect or guaranteed safe replay with the same idempotency key.
- With `o200k_base`, the four setup files went from 5,334 to 2,916 tokens. Paired simulations covered inspection, setup, recovery and timing. A follow-up checked a pending write. Live completion rates remain unmeasured.
- Scope is `goal-loop-runner` in plugin-shared 0.1.31. Restore affected guidance if requirements, recovery evidence or stopping conditions are lost. Preserve task records and revalidate.

## 2026-11-05: Keep local goal folders in the opened workspace

- Trigger/evidence: the user explicitly requested that goal folders live under
  the folder opened in Codex instead of a user-level directory.
- Change: anchor default and local-fallback records at
  `<opened-workspace>/.codex/goals/<goal-slug>/`; record the root before changing
  directories or creating worktrees. Preserve explicit paths and mandated canonical storage.
- Validation: skill schema, local links and exact diff review. Check that a later
  worktree/cwd change preserves the recorded root and an unavailable root prompts
  for its location rather than defaulting to the user profile.
- Scope: goal-loop-runner storage guidance and plugin version 0.1.27. Account caches,
  canonical private memory and existing goal records are not implicitly moved.
- Rollback: change this preference only on a later user instruction; preserve
  discoverable recovery paths when relocating an existing goal.

## 2026-10-26: Move global guidance into conditional skill references

- Trigger: the user requested an empty machine-global AGENTS.md and portable skill
  guidance, with Work IQ instructions applying only to company work.
- Change: retain Goal continuation in the entrypoint and route company Teams tasks
  to a dedicated Work IQ reference; use a machine-resolved CODEX_HOME cache path.
- Evidence: the source global file contains only continuation and routine Work IQ
  sections. Both are covered; no account/recipient data is published. Personal
  development does not load the company reference.
- Validation: skill validation, local links, metadata and migration coverage review;
  verify published/installed guidance before clearing the global source.
- Scope: goal-loop-runner and plugin version 0.1.24; the user's local global file.
  Explicit-only invocation and existing messaging authority remain unchanged.
- Rollback: restore the local backup if content was lost during migration; preserve
  the company-only routing and native continuation preference unless the user changes them.

## 2026-10-26: Keep native continuation in the current chat

- Trigger: an explicit user preference rejects opening another Codex agent to pursue
  a goal and requests native continuation/interval scanning as the default.
- Change: remove external CLI scheduler, standalone-chat and secondary-agent recipes
  from the goal runner and its linked scheduling skills/references; record the boundary
  in skill descriptions and existing UI metadata. Default to native Goal continuation
  with host defaults, using a supported same-chat schedule only for a requested cadence.
- Evidence: official configuration documentation describes `features.goals` as persisted
  goals and automatic continuation, on by default; official long-running-work guidance
  keeps a goal in its current chat; scheduled-task docs support minute-based same-chat
  schedules. These sources establish no exact scanner interval or session-specific run.
- Validation: validate all three affected skills, local links, JSON/YAML and exact diff;
  reject remaining affirmative recipes for separate agents or external schedulers.
- Scope: shared goal-loop-runner, goal-loop-runner-endless and codex-scheduled-followups;
  task/runtime details remain private. Preserve explicit-only invocation and host lifecycle rules.
  The user's follow-up explicitly adds extra terminals to the continuation prohibition
  and preserves separately authorized validation rules; record both in the portable skill.
- Rollback: correct capability claims if current official guidance or runtime evidence
  differs; preserve the user-established prohibition unless the user changes it.

## 2026-10-05: Reduce entrypoint context through conditional references

- Trigger: the user requested optimization after discussing a roughly 9 KB entrypoint.
- Change: consolidate repeated contract, requirement, recovery, iteration and completion
  rules in `SKILL.md`; move fuzzy-input review, browser/account selection, scheduling,
  process recovery and skill-evolution procedures into linked conditional references.
  Connect unattended handoff directly to scheduling and retain its execution safeguards.
- Evidence: the entrypoint decreases from 30,068 to 8,719 UTF-8 bytes (71.0%); even with
  CRLF line endings it stays below 9,000 bytes. Including the unchanged recovery and
  creation templates, the core setup reading decreases from 48,352 to 27,003 bytes.
  These are file-size measurements, not model-token counts, speed or quality benchmarks.
- Validation: creator validation, 16 local Markdown links, plugin/catalog JSON,
  unchanged UI YAML and explicit-only policy, and Git whitespace checks pass. Browser,
  managed-process and fuzzy-review procedures retain their original text. Existing state,
  requirements and recovery resources are byte-identical. Dedicated instruction review
  covers amendments, uncertain writes, evidence reuse, incomplete acceptance, identity
  selection, scheduling authorization, unavailable users and provisional learning.
- Scope: this skill's instructions/references and plugin version 0.1.22. No native Goal,
  execution loop, model benchmark or scheduler is created by this editing task.
- Rollback: revert the routing/consolidation if a later run misses a required procedure,
  loses user requirements or weakens an objective gate; preserve task records and accepted
  evidence, restore the affected rule, and revalidate before relying on it.

## 2026-10-04: Restore execution state efficiently after compaction

- Trigger: the user requested stronger post-compaction performance by preserving the
  execution context needed to continue all original goals efficiently.
- Change: add a recovery protocol and structured state fields for effective decisions,
  workspace/artifact revisions, evidence scope/freshness, failed-method retry conditions,
  next-action dependencies, unresolved external operations, and live runtime ownership.
  Save at meaningful events, persist external intent before dispatch, restore complete
  user requirements, and retrieve detailed records only as the next action needs them.
- Evidence: the previous state template retained checkpoint and iteration summaries,
  but lacked structured workspace/decision/evidence/operation records and a sequenced
  drift-reconciliation procedure. This implements a user-established operating rule;
  it makes no measured performance claim or claim of a long-running execution test.
- Validation: the creator validator, seven local Markdown links, plugin/catalog JSON,
  UI YAML, and Git whitespace checks pass. Instruction review covers unchanged-evidence
  reuse, requirement/dependency changes, interrupted writes, workspace drift, and
  missing/inconsistent records. No Goal, execution loop, or scheduler was started.
- Scope: this skill, state template, recovery/handoff references, UI metadata, and
  plugin version 0.1.21. Explicit-only invocation and inspection-only boundaries remain.
- Rollback: revert the affected guidance if recovery loses requirement coverage or
  misclassifies changed artifacts/uncertain effects; preserve task records and accepted
  evidence, then revalidate affected requirements before continuing.

## 2026-10-04: Preserve and audit every user requirement

- Trigger: the user established a durable requirement to capture all task-relevant user
  requirements and amendments, recover them after compaction, and audit them at completion.
- Change: add a separate requirements ledger/template, source and amendment tracking,
  recovery rules, and per-requirement evidence gates; connect them to state, iteration,
  compaction, final status, and unattended handoff. Keep inspection/authoring separate
  from starting execution, and keep secret values out of requirement records.
- Evidence: the prior skill retained corrections and amendments in compact state but
  did not require a complete requirement register or a completion audit of every item.
  This update implements an explicit user-established operating requirement; it does
  not claim long-running behavioral validation or start a goal loop.
- Validation: the private creator's skill validator passes; all five local Markdown
  links resolve; plugin/catalog JSON and UI YAML parse; explicit-only invocation is
  preserved; Git whitespace checks pass. No execution loop was used for validation.
- Scope: this skill and its templates/handoff reference; plugin version advances to
  distribute the revised instructions while preserving explicit-only invocation.
- Rollback: revert this change if ledger reconciliation cannot preserve authoritative
  intent or prevents permitted independent work; keep existing task ledgers intact.
