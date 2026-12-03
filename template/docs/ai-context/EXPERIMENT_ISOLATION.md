# EXPERIMENT_ISOLATION — {{PROJECT_NAME}}

Use this guide when the project runs isolated experiments: alternative models,
prompts, pipelines, indexes, datasets, or benchmark variants.

Goals:

- compare variants without contaminating canonical data
- keep source data immutable
- keep experiment artifacts reproducible
- keep gitignored heavy output out of the repo

---

## 1. Never mutate canonical data in an experiment

Canonical/source data stays read-only during experiments.

Typical split:

```text
data/                  canonical/source data
data_experiments/      experiment sandboxes
data/<index>/          canonical retrieval artifacts
```

Rules:

- Never edit `data/processed/**` or equivalent canonical output during an experiment.
- Copy into a new experiment root instead.
- Record which canonical artifacts an experiment used.

---

## 2. Environment-driven roots

Experiment paths should be resolved from environment variables, not hardcoded
inside logic or scripts.

Example:

```bash
APP_DATA_ROOT=/path/to/project/data
APP_EXPERIMENT_ROOT=/path/to/project/data_experiments/model-a
APP_EXPERIMENT_MODEL_VARIANT_01=example-model-id
```

Rules:

- Default to the canonical root when no experiment env var is set.
- Fail clearly when an experiment root exists but has no required data structure.
- Do not branch code on absolute machine paths.

---

## 3. Experiment index isolation

If the project has retrieval/indexes:

- Use a separate database/vector store path per experiment root when supported.
- Rebuild BM25/vector/cache artifacts inside the experiment sandbox.
- Never point an experiment at the canonical vector store.
- Record index counts before and after rebuild.

---

## 4. Compare variants honestly

An experiment report should include:

- exact root and model/prompt variant identifiers
- canonical source snapshot used
- generated_at
- run counts for each metric
- median/mean when multiple runs are available
- known skipped analyses or missing artifacts

Do not compare one experiment root directly with a differently prepared canonical
corpus without saying so explicitly.

---

## 5. Gitignore policy

Experiment outputs are usually local-only. Ignore patterns such as:

```gitignore
data_experiments/
evaluation/rendered/
```

Only commit experiment code, configuration templates, and evaluation docs by
default. Commit experiment artifacts only when the owner explicitly requests it.

---

## 6. Verification checklist

Before treating an experiment as complete:

- [ ] Canonical data was not mutated
- [ ] Experiment root and data paths came from env/project config
- [ ] Index artifacts were rebuilt inside the experiment root
- [ ] Each comparison states run count and source artifacts
- [ ] Heavy outputs are gitignored
- [ ] Report includes `generated_at`