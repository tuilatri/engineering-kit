# FEATURE_MAP — {{PROJECT_NAME}}

This map lists the behaviors an agent must not silently break. It is the behavior contract for verification.

Fill this before the first behavior-facing change. A missing row is a process gap; it is not a PASS.

---

## How to use

1. Every changed behavior must point to one row here.
2. If the change adds a new invariant, add the row in the same PR.
3. If the change intentionally changes an invariant, link the owner-approved plan that authorized it.
4. Do not claim regression-free if a row is unverified.

---

## Feature map

| Behavior invariant | Authority / source of truth | Failure mode | Verification signal | One-way-door? |
|---|---|---|---|---|
| *(example only)* CSV import rejects duplicate customer IDs | `docs/ai-context/ARCHITECTURE.md` + importer tests | duplicate records imported silently | fixture with duplicate IDs fails importer | No |
| {{PROJECT_BEHAVIOR_INVARIANTS}} | | | | |

---

## Required sections to fill

- Critical user-visible behaviors
- Data correctness invariants
- Security/authorization invariants
- External contract invariants: API shape, CLI output, file format, schedule
- Fail-closed states: what must refuse instead of guessing

---

## Enforcement

- Every critical invariant should have at least one deterministic check: unit test, integration test, lint rule, or gate.
- If an invariant has no mechanical check yet, record it as an explicit gap in `CORRECT_REFLECT_LOOP.md`.
- Feature Map entries must be updated when behavior changes; do not leave stale rows.

---

## Verification entry point

Point to the deterministic command that checks these invariants. Example:

```bash
<project-command> --verify-domain-behavior
```

If the command is missing or artifacts are missing, report `MISSING ARTIFACT`, never PASS.