# CORRECT_REFLECT_LOOP — {{PROJECT_NAME}}

Use this loop when an agent repeats the same class of mistake. Do not keep fixing the same symptom in prose.

---

## Trigger

Escalate when either condition is true:

1. The same correction is requested a second time in a task.
2. A known trap reappears in a new file/module/changed scope.

---

## Fix escalation order

Fix at the highest layer that prevents recurrence:

1. **Architecture / module boundary** — make the wrong shape hard to represent.
2. **Types / data schema** — reject invalid state at parse time.
3. **Lint / static analysis** — mechanically fail on the pattern.
4. **Test / gate** — fail when the invariant breaks.
5. **Docs** — only after mechanical enforcement is proven stable.

Do not stop at prose if a mechanical check is possible.

---

## Required table

When a new trap is discovered, record:

| Mistake / trap | Current enforcement | Gap / next action | Evidence |
|---|---|---|---|
| *(example only)* CSV import accepted duplicate IDs | `tests/test_import_csv.py` | Add schema-level unique constraint | pytest output + artifact path |

A mistake with no mechanical enforcement may stay temporarily, but must be listed as a gap, not ignored.

---

## Reflect after larger work

For large refactors, migrations, pipeline changes, or benchmark work:

1. List what was unexpectedly slow.
2. List repeated correction classes.
3. Decide what structure should own the correction next time.
4. Propose exactly one archive step: new lint rule, gate, test, or skill edit.

---

## Tool

Run:

```bash
python scripts/evaluation/correct_reflect_scan.py
```

Output:

- trap heading
- detected mechanical enforcement markers
- gap flag
- local JSON evidence

The scanner never edits docs or data. It reports what is already enforceable.