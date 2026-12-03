# AGENTS.md — {{PROJECT_NAME}}

> Constitution for every agent working in this repo. Copy the principles; keep them current with the code.

<!-- GitNexus: run `npx gitnexus analyze` once code exists — this block is auto-generated. -->

---

# Project Source of Truth

- **Read first:** `docs/ai-context/README.md` — index of all context docs.
- **Read before editing:** per the Doc Trigger table below — one condition, two directions (read before + update after).
- **`drafts/` is gitignored and NOT a source of truth.**
- **`HOW_TO_RUN.txt` contains real credentials** (gitignored) — read it to check config, never quote its values.

---

# Pre-Task Checklist (mandatory, in order)

1. **Re-read AGENTS.md** — refresh rules
2. **Read `docs/ai-context/BEHAVIORAL_GUIDELINES.md`** — principles + skill selection
3. **Read `docs/ai-context/KNOWN_TRAPS.md`** — avoid known pitfalls
4. **Check the Doc Trigger table** — read the matching doc files. Declare it in the first line of your reply.
5. **Before EVERY edit** — run impact analysis on the target symbol
6. **Large task (≥3 files, ≥5 changes)** — create a hierarchical plan (see Workflow Contract; plan-first applies to all non-trivial work)
7. **Before committing** — run detect_changes() to confirm scope
8. 🔴 **Tasks must have immutable IDs** (`P2-9`, `PR #7`) — never "item N"

---

# Plan & Task Documents

**MANDATORY**: create `implementation_plan.md` + `task.md` in `drafts/plans/<MMDDYY>_<n>_<status>/`.

`<status>` lifecycle:
- `draft` — new plan, work in progress.
- `done` — every task in `task.md` is `[x]` and its verification passed.
- `cancelled` — stopped by owner decision; append `Status: cancelled — <reason>` to `task.md` and leave unfinished boxes unchecked.

Tick `[x]` as each task finishes, not in one batch at the end. Rename the folder to `_done` when the last task verifies green, or to `_cancelled` when the owner stops it.

# Plan Quality Gate (mandatory for every plan)

A plan is not complete unless it includes all three items below.

1. **At least three independent evaluation angles** relevant to the project:
   - data/process angle when data, persistence, limits, or async work is involved
   - implementation/domain angle for the code path actually being changed
   - verification/risk angle for failure modes and rollback
   Replace the angle names with your project's real disciplines, but keep the count at three or more.

2. **At least three blindspots or hard edge cases** that could break during real execution.

3. **An explicit mitigation strategy** for each blindspot listed above.

Plan threshold is deliberately narrow:

- questions, read-only inspections, reports, and clearly labelled one-line fixes: no plan required
- non-trivial changes, changes across 3+ files, or changes spanning multiple components: plan required
- when in doubt: plan first

# Activation Report (required for non-trivial tasks)

For every non-trivial implementation task, before executing changes, the agent
must print a short activation block proving resources were actually selected.

Questions, read-only inspections, and pure reports do not require this block.

Required format:

```text
📌 Activation Report
- Rules: [loaded rule/contract files, or N/A]
- Agent: [role name, e.g. backend engineer, QA reviewer, orchestrator]
- Skills: [skills actually loaded, or N/A]
- Workflow: [plan/debug/enhance/verify workflow used, or N/A]
- Artifacts: implementation_plan.md ✅/⬜ | task.md ✅/⬜
```

Rules:

1. This block is short; it is not a substitute for planning or verification.
2. If a resource is not applicable, write `N/A`, not a guessed name.
3. The agent must not claim a loaded skill/rule that was not actually consulted.
4. If a plan is required by the Plan Quality Gate, artifacts must show the plan files.

# Workflow Contract (owner-approved pattern)

For every **non-trivial** request (code/config/docs/skill changes, or ≥3 files), follow this loop:

1. **Classify** — questions, read-only inspection/reports, and a clearly labelled one-line typo fix with "làm luôn" are exempt; when in doubt, plan.
2. **Plan first** — before any edit, create `implementation_plan.md` + `task.md` in `drafts/plans/<MMDDYY>_<n>_<status>/` with immutable IDs, exact files/interfaces and verification steps. Then **STOP** in the same turn — wait for owner approval.
3. **Execute after approval** — implement exactly the approved plan; surface any deviation first. When executing a ticket in `docs/tickets/`, rename `open-… → doing-…` at start and `doing-… → done-…` only after green verification. **State lives in the filename — never change it by editing the body.**
4. **Verify & repair** — run the gates relevant to scope; on failure, fix until all green; quote real command output — never claim success from memory.
5. **QA & Audit Sign-Off** — before claiming completion for a larger milestone, trigger an independent review pass. Confirm every acceptance criterion has measurable evidence. Do not close a milestone based on judgement alone when a gate or artifact exists.
6. **Stop clean** — when verification is green, stop. **Do NOT commit or push unless the owner explicitly asks in that same turn.** A push/PR/merge request does **NOT** imply commit permission — ask first when changes are uncommitted.
7. **Ambiguity guard** — the owner can force planning with "plan" / "follow the process", or force immediate action with "làm luôn" / "just do it".

# Commit Message Convention

- Prefixes: `feat:` `fix:` `refactor:` `chore:` `style:` `docs:` `test:` `perf:` + scope
- Subject ≤ 72 chars, English

# Language
- Owner-facing chat and explanations: {{CHAT_LANGUAGE}}
- Code, identifiers, technical docs, commands, paths, commit subjects: English
- Process rules may be localized to the owner language when the project prefers it, but technical accuracy and English commands/paths must not be weakened.

---

# Standing Rules

1. **`drafts/` is gitignored, not a source of truth.** Need context → read `docs/ai-context/`.
2. Read the matching doc per the Doc Trigger before editing.
3. Details: `.agent/rules/` — read only when the task needs it.
4. Plan/task docs: `drafts/plans/<MMDDYY>_<n>_<status>/`.
5. End of task: report status + propose a commit message.
6. **Test gate:** run the project's verify gate (declared in Quick Facts). Current counts live in `docs/ai-context/TESTING_GUIDE.md` §1 — measure, never guess.
7. **Never commit secrets.** `.env`, `.env.*`, credential files — gitignored. Never quote values.
8. **Never commit build output / dependencies / runtime data.**
9. **No implicit commit/push** — only when the owner explicitly asks in the current turn (see Workflow Contract step 5). Push/PR/merge ≠ commit permission: if changes are uncommitted, ask first.
10. **Repeated agent failure must move to enforcement**, not stay prose-only — see `docs/ai-context/CORRECT_REFLECT_LOOP.md`.
11. **Every reported metric needs provenance**, run count, and `generated_at` — see `docs/ai-context/EXPLAIN_THE_NUMBER.md`.
12. **Every skill/prompt/workflow change needs baseline vs treatment evidence** when it affects behavior — see `docs/ai-context/SKILL_EVAL.md`.

---

# Doc Trigger — one condition, two directions

| Task touches | Read **before** editing | Update **when changed** |
|---|---|---|
| any endpoint in `backend/app/api/` *(project-specific)* | `docs/ai-context/API_MAP.md` | ✔ |
| any service in `backend/app/services/` *(project-specific)* | `docs/ai-context/ARCHITECTURE.md` §2, §5 | ✔ |
| any route in `frontend/src/app/` *(project-specific)* | `docs/ai-context/FRONTEND_MAP.md` §1 | ✔ |
| anything in `frontend/src/components/` *(project-specific)* | `docs/ai-context/FRONTEND_MAP.md` §2–§5 | ✔ |
| backend/tests or pytest config | `docs/ai-context/TESTING_GUIDE.md` | ✔ |
| `docs/tickets/` or `docs/specs/` | `docs/agents/issue-tracker-local.md` (state = filename rename) | ✔ |
| repo structure, adding/removing apps | `docs/ai-context/MODULE_MAP.md` | ✔ |
| behavior-facing change | `docs/ai-context/FEATURE_MAP.md` + `docs/ai-context/VERIFICATION_HARNESS.md` | ✔ |
| repeated agent failure/trap | `docs/ai-context/CORRECT_REFLECT_LOOP.md` | ✔ |
| skill/prompt/workflow change | `docs/ai-context/SKILL_EVAL.md` | ✔ |
| reporting metrics/benchmarks | `docs/ai-context/EXPLAIN_THE_NUMBER.md` | ✔ |
| assigning work by role/model lane | `docs/ai-context/ROLE_MODEL_ROUTING.md` | ✔ |
| `HOW_TO_RUN.txt`, `.env*` | Standing Rules 7 | ✔ |
| add/change gates, claims | `kit.config.json` (+ `kit.config.schema.json`) | ✔ |
| CI/test/ORM traps | `docs/ai-context/KNOWN_TRAPS.md` | — |
| Skill selection / principles | `docs/ai-context/BEHAVIORAL_GUIDELINES.md` | — |

**Declare:** the first line of every reply must declare loaded context.

- English: `Read: <file list>`
- Non-English owner language: use the project-approved localized form, for example Vietnamese: `Đã đọc: <file list>`

**Authority:** docs describe the **existing code**. When docs contradict code ⇒ **code is right, docs are wrong.**

---

# Optional Code Intelligence Safety

Use this section only when the project has a code intelligence tool or equivalent symbol graph.

- Before editing a function/class/method/symbol, run impact analysis and report the blast radius to the owner.
- Escalate HIGH or CRITICAL risk before proceeding.
- Never rename symbols with blind find-and-replace; use a rename operation that understands call sites.
- Before committing, run the tool's changed-symbol/diff scope check and confirm only expected scope changed.
- If the project has no code intelligence tool, mark this section `N/A` instead of weakening the rule.

---

# Quick Facts — {{MEASURE, fill in this project's numbers}}

| | |
|---|---|
| Apps | *(fill in: stack + non-empty line count per app — measure with `git ls-files` + count non-empty lines)* |
| Backend entry | *(fill in: run command)* |
| Frontend entry | *(fill in: run + test command)* |
| DB | *(fill in: DB type, name, convention)* |
| Auth | *(fill in: scheme, cookie/session, gate)* |
| Agent roles | `.claude/agents/` — *(fill in count)* role files, native frontmatter, body referencing `docs/ai-context/` |
| Verify | `node scripts/verify.mjs` — gates read from `kit.config.json` (`--fast` skips `slow` tags, `--list` to list them) |
