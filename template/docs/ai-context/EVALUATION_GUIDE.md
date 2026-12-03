# EVALUATION_GUIDE — {{PROJECT_NAME}}

Evidence is only useful if it is reproducible. This guide defines the minimum
standard for evaluation artifacts, dashboards, notebooks, and reports.

---

## 1. Evidence standard

Every evaluation artifact must answer:

1. **What was measured?**
2. **From which real artifact was it loaded?**
3. **When was it generated?**
4. **What is missing if the artifact is unavailable?**
5. **What command reproduces it?**

Do not present a number unless it can be traced to a real artifact or a real
command output.

---

## 2. Executable Evidence Notebook Pattern

For notebooks used as evidence:

- Read real artifact files; do not retype or hardcode results.
- Normalize and summarize inside code, not in prose alone.
- Display `generated_at` at execution time.
- If an artifact is missing, render an explicit `MISSING ARTIFACT` notice.
  Never silently skip missing evidence.
- If a value cannot be computed, show `N/A` or raise an error. Do not estimate.
- Execute the notebook before treating it as evidence.
- Keep a small execution log noting command, timestamp, and result.

Recommended execution shape:

```powershell
$repo = (Resolve-Path .).Path
$python = "<project-python>"
foreach ($nb in Get-ChildItem "$repo\evaluation\*.ipynb") {
  & $python -m nbconvert --to notebook --execute --inplace $nb.FullName --ExecutePreprocessor.timeout=900
}
```

Recommended evidence log fields:

```json
{
  "generated_at": "YYYY-MM-DDTHH:MM:SSZ",
  "result": "PASS/FAIL",
  "artifacts_read": ["path/to/artifact.json"],
  "notebook": "path/to/notebook.ipynb"
}
```

---

## 3. Artifact locations

Recommended local-only output patterns:

- `data/exports/...` for machine-exported results
- `evaluation/...` for notebooks and human-readable evidence
- `evaluation/rendered/...` for HTML/PDF renders that should not be committed
- `drafts/plans/...` for working plans and tasks, not evidence

Commit evidence code and documented artifacts. Do not commit rendered local
outputs unless the owner explicitly wants them tracked.

---

## 4. Comparison discipline

When comparing before/after or model A/model B:

- Run both sides on the same artifacts or same input set whenever possible.
- Record run count.
- Report median and, when needed, mean.
- Do not cherry-pick a single outlier run as proof.
- Label unstable results explicitly.
- Keep the original baseline numbers unchanged when they are historical.

---

## 5. Verification checklist

Before claiming evaluation work is complete:

- [ ] Every displayed number is loaded from a real artifact or command output.
- [ ] Every notebook was executed after the latest code/data change.
- [ ] Missing artifacts are explicit, not silently skipped.
- [ ] `generated_at` exists for each run.
- [ ] Before/after comparisons use the same scope.
- [ ] Local heavy outputs are gitignored.
- [ ] Relevant project verify gates passed with real command output.