# ROLE_MODEL_ROUTING — {{PROJECT_NAME}}

This is not a replacement for an application's runtime router. It documents work lanes so the right resource is used and constrained machines stay predictable.

---

## Work lanes

| Work lane | Preferred lane | Why |
|---|---|---|
| File/module discovery and impact analysis | code intelligence/read-only exploration | avoids blind edits and accidental scope |
| Deterministic validation | local scripts/tests/gates | fast, reproducible, cheap |
| Heavy data/OCR/index jobs | local batch phase | resource-heavy, phase separately from serving |
| Simple local reasoning | local model if one exists | avoids cloud cost for trivial work |
| Complex cross-document reasoning | cloud model if available | context/reasoning quality |
| Legal/security/destructive decisions | human/owner approval | one-way-door risk is not delegated |

---

## Hardware sequencing rules

For constrained machines:

- Run heavy ingestion/indexing and model serving as separate phases.
- Unload the local model before starting a heavy batch job when resource pressure is high.
- Do not co-load multiple large models unless the machine has proven capacity.
- Record the model/provider/resource phase in experiment reports when comparing model behavior.

---

## Runtime owner

Runtime answer routing belongs to the application's existing router. Do not create a second routing engine in agent docs unless a separate code change is explicitly approved.

---

## Agent role mapping

Point each role to the project role cards in `.claude/agents/`. Replace this with actual filenames:

- `{{AGENT_ROLE_FILES}}`

Add domain roles only when they own a real scope. A role without verification commands is noise.

---

## Human approval lanes

Never automate without explicit owner instruction:

- merge to `main`
- releases/tags
- data deletion
- security-sensitive config changes
- authority-changing production writes
- external-facing publication