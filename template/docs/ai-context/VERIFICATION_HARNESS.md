# VERIFICATION_HARNESS — {{PROJECT_NAME}}

This document defines the minimum evidence standard for changes that affect behavior.

Core rule: compilation, lint, and broad tests are not sufficient proof for behavior-facing changes. Prove the real artifact or run the real command.

---

## Evidence types

Acceptable evidence:

- integration test output with concrete counts
- CLI command output with exit code
- real app/API request evidence
- data audit output with artifact path
- executed notebook output with `generated_at`
- rendered output evidence for user-facing changes

Not sufficient alone for behavior changes:

- “it compiles”
- “unit tests pass” when the changed behavior is not covered
- “the model says it is correct”
- “the code looks right”
- PASS without an artifact path

---

## Change-type table

| Change type | Minimum verification |
|---|---|
| API endpoint | endpoint/integration evidence + auth/error checks |
| data pipeline | data audit + row/count evidence + rerun result |
| retrieval | retrieval benchmark precision + affected case IDs |
| UI behavior | real-render or app-driver evidence |
| prompt/skill/workflow | baseline/treatment comparison per `SKILL_EVAL.md` |
| docs/report-only | doc-truth + metric evidence checker |

---

## Required evidence bundle

For a non-trivial change, report:

- changed files
- commands run
- exit code
- key output lines
- affected tests or case IDs
- artifact paths
- `generated_at` for new artifacts
- before/after metric change and why

---

## Missing artifacts

If a required artifact is unavailable, output:

```text
MISSING ARTIFACT: <path or command>
```

Do not convert missing evidence into PASS. Missing evidence must remain an explicit `INCOMPLETE`.

---

## Do not

- Do not edit tests/answer keys to force green.
- Do not weaken thresholds to make a milestone pass.
- Do not claim PASS without real evidence.
- Do not treat a broad lint pass as proof of domain correctness.