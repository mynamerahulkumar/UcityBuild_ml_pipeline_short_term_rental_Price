# Task: Fix All Failed Udacity Rubrics and Create a Complete Verification README

Act as a senior ML engineer and Udacity project reviewer. Thoroughly inspect my existing repository, identify why the nine rubric items received “Needs Improvement” or failed verification, fix the issues where necessary, and prepare clear evidence for resubmission.

Do not rebuild the project unnecessarily. The reviewer said that most of the implementation is already correct; the main gaps are remote verification, W&B artifact aliases, run evidence, model evaluation, lineage, and release validation.

## 1. Project details

**Project:** Build an ML Pipeline for Short-term Rental Prices in NYC

**GitHub repository:**  
https://github.com/mynamerahulkumar/UcityBuild_ml_pipeline_short_term_rental_Price

**W&B project:**  
https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb

**GitHub releases:**
- Version 1.0.0: https://github.com/mynamerahulkumar/UcityBuild_ml_pipeline_short_term_rental_Price/releases/tag/1.0.0
- Version 1.0.1: https://github.com/mynamerahulkumar/UcityBuild_ml_pipeline_short_term_rental_Price/releases/tag/1.0.1

**Environment and working preferences:**
- I work locally on a MacBook Pro M4 Pro with Apple Silicon.
- I use Cursor, GitHub, W&B, MLflow, Hydra, and scikit-learn.
- Use GitHub only. Do not introduce Azure DevOps, Azure Repos, or other repository hosting.
- Prefer local execution wherever the existing project supports it.
- Do not expose, print, commit, or document API keys, passwords, access tokens, or other secrets.

## 2. First: Inspect the entire project before changing anything

Read and understand:

- `README.md`
- `main.py`
- `config.yaml`
- `environment.yml`
- `conda.yml`
- `scripts/`
- `components/`
- `src/`
- All MLproject and Conda environment files
- Existing tests
- Existing Git tags and release-related code
- Existing documentation and execution instructions

Inspect the current Git branch and working tree before editing. Do not overwrite existing user work.

Check the existing pipeline architecture and preserve the working implementation. In particular, understand the following steps:

1. `download`
2. `basic_cleaning`
3. `data_check`
4. `data_split`
5. `train_random_forest`
6. `test_regression_model` (currently excluded from the normal default pipeline but should remain executable as a separate evaluation step)

Verify how W&B artifacts are downloaded, produced, versioned, and consumed by downstream components.

Do not assume that information documented in the existing README is independently verified. Distinguish:
- Verified by inspecting code
- Verified by a successful local execution
- Verified through W&B
- Documented previously but not independently verified
- Still needs manual verification

## 3. Fix and verify all nine failed/Needs Improvement rubric items

### Rubric 1 — Reference alias for `clean_sample.csv`

Inspect all versions of the W&B artifact `clean_sample.csv`.

Verify:
- Which artifact version is the original cleaned sample1 baseline.
- Which version is currently marked `reference`.
- Which version is marked `latest`.
- Whether `main.py` and the data-check component use the intended aliases.
- Whether the configured reference and current dataset are correctly compared for data drift.

Important: Do not blindly move the `reference` alias to a newer artifact version. A reference dataset used for data-drift comparison should normally remain a stable baseline. First inspect the artifact versions, sample provenance, and reviewer feedback. Explain the difference between the original baseline and the newest dataset.

If the Udacity rubric explicitly requires the newest intended baseline version to carry `reference`, identify that exact version and explain the consequence before changing the alias. Do not make an irreversible or externally visible W&B change without my approval.

Document the exact W&B steps required to verify or correct the alias.

### Rubric 2 — Successful pipeline execution and data splitting

Verify the `train_val_test_split` component.

Confirm:
- The split uses the configured test size of 0.2.
- The training/validation dataset is produced as `trainval_data.csv`.
- The held-out dataset is produced as `test_data.csv`.
- Both artifacts are uploaded successfully to W&B.
- The artifact versions and producer runs are identifiable.
- The training component consumes the intended `trainval_data.csv` artifact.

Run the split component locally where feasible.

Record the actual row counts and split proportions from execution. Do not invent them.

### Rubric 3 — `random_forest_export` model artifact

Verify:
- The trained model is saved through MLflow.
- The model artifact is uploaded to W&B.
- The artifact name is `random_forest_export`.
- The artifact is stored as a model export.
- It can be downloaded and loaded using `mlflow.sklearn.load_model`.
- It can make a prediction on a suitable sample.

Perform a local artifact-load and prediction test when credentials and artifact access permit.

Record the actual artifact version, producing W&B run ID, successful load result, and prediction-test result.

Do not claim successful model loading unless it was actually tested.

### Rubric 4 — Training with different hyperparameters

Inspect the W&B runs for the `train_random_forest` job.

The reviewer needs at least three successful runs with distinct hyperparameter configurations to verify experimentation.

Check:
- At least three completed successful runs.
- Different configurations are actually used.
- Validation MAE and R² are logged.
- Each run can be associated with its configuration and model artifact, where applicable.

The project previously documented a 15-combination hyperparameter experiment. Inspect the actual W&B run history instead of assuming that all 15 runs succeeded.

If fewer than three successful distinct configurations exist, identify the smallest safe set of additional experiments required. Use the existing configuration mechanism and do not overwrite the current best configuration.

Create a table with actual results:

| Run ID | n_estimators | max_depth | max_features | Validation MAE | Validation R² | Status |
|---|---:|---:|---:|---:|---:|---|

Only insert values obtained from verified runs. Use `Pending verification` where evidence cannot be accessed.

### Rubric 5 — Best model and `prod` alias

Inspect the model artifacts and identify the best-performing model based on the validation metric used by this project.

The existing README identifies:
- Candidate winning run: `zyzw136a`
- Candidate model artifact version: `random_forest_export:v12`
- Candidate configuration: `max_tfidf_features=30` and `random_forest.max_features=0.33`
- Candidate `prod` alias: version 12

Independently verify whether these details remain correct.

Check that the `prod` alias is attached to the actual winning model artifact version, rather than merely documented as a tag or written in README text.

Do not move the `prod` alias until the winning version is verified and I have approved the external W&B change.

Document:
- Current alias
- Winning run ID
- Winning artifact version
- Validation MAE and R²
- Direct W&B link

### Rubric 6 — Test-set evaluation and model generalization

Verify the `test_regression_model` component.

The project should evaluate the selected model against the held-out test dataset, not the training or validation dataset.

Check:
- The model is loaded from the correct `random_forest_export` artifact or approved `prod` alias.
- The test component uses the corresponding held-out `test_data.csv` artifact.
- MAE and R² are logged.
- Validation and test metrics are compared.
- The result is interpreted carefully for evidence of generalization.

The component should be executable independently.

Test the existing command:

```bash
mlflow run . -P steps=test_regression_model
```

If the default aliases select mismatched artifact versions, document and use a version-specific evaluation command:

```bash
mlflow run components/test_regression_model \
  -P mlflow_model=random_forest_export:prod \
  -P test_dataset=test_data.csv:<MATCHING_VERSION>
```

Replace `<MATCHING_VERSION>` only after identifying the correct held-out dataset version. Do not guess.

Record actual test MAE, test R², validation MAE, validation R², the model version, and the test dataset version.

### Rubric 7 — W&B pipeline lineage visualization

Inspect the artifact lineage in W&B.

The expected lineage should make the pipeline data flow understandable:

`sample.csv → clean_sample.csv → trainval_data.csv → random_forest_export`

The split operation also produces `test_data.csv` as a separate output.

The data-check component consumes the cleaned data and its reference but may not produce another dataset artifact. Document the actual lineage shown by W&B instead of drawing a fictional lineage.

Verify:
- Upstream artifacts
- Producer runs
- Downstream consumers
- Model artifact relationship to training data
- Held-out test artifact relationship to the split run

Provide the exact W&B navigation instructions and the best direct link available.

### Rubric 8 — Release 1.0.0 must demonstrate the expected initial failure with sample2

Test the original release tag `1.0.0` against `sample2.csv`.

Use:

```bash
mlflow run https://github.com/mynamerahulkumar/UcityBuild_ml_pipeline_short_term_rental_Price.git \
  -v 1.0.0 \
  -P hydra_options="etl.sample='sample2.csv'"
```

Expected behavior according to the existing project documentation:
- The geographic boundary validation test, `test_proper_boundaries`, should fail because the original cleaning implementation does not yet filter the out-of-bounds record.
- Other data tests should be reported accurately.
- The failure should demonstrate the initial problem that the next release fixes.

Verify the actual result. Do not describe an environment or dependency error as the expected geographic test failure.

Do not modify the `1.0.0` tag or rewrite its release history.

Capture the actual logs and W&B run link if available.

### Rubric 9 — Release 1.0.1 must successfully fix the problem

Test release `1.0.1` against `sample2.csv`:

```bash
mlflow run https://github.com/mynamerahulkumar/UcityBuild_ml_pipeline_short_term_rental_Price.git \
  -v 1.0.1 \
  -P hydra_options="etl.sample='sample2.csv'"
```

Inspect the tagged source code and verify that geographic filtering is present in the release.

Previously documented expected behavior:
- All six data-check tests pass.
- The out-of-bounds record is removed.
- The pipeline proceeds to data splitting.
- Random Forest training completes.
- A new `random_forest_export` artifact version is produced.

These are expectations to verify, not facts to copy blindly.

Record:
- Actual release tag and commit
- Actual command and execution date
- Actual data-check results
- Actual number of rows removed, if determinable
- Actual split artifact versions
- Actual model artifact version
- Actual training metrics
- W&B run and artifact links

Do not modify either existing Git release tag or push a new release without my approval.

## 4. Create ONE comprehensive README for rubric remediation

Create this file in the repository root:

`RUBRIC_REMEDIATION_README.md`

Do not overwrite the existing `README.md`. Do not create multiple competing remediation READMEs.

This new README must be professional, detailed, easy for a Udacity reviewer to follow, and based on actual project evidence.

Use the following structure.

### A. Project and submission links

Include:
- GitHub repository
- Main branch
- W&B project
- GitHub release 1.0.0
- GitHub release 1.0.1

Where possible, add direct links to relevant W&B runs and artifacts. Do not invent URLs or use links that have not been checked.

### B. Executive summary

Explain:
- What the project does.
- How the ML pipeline is organized.
- Which tools are used.
- What was already implemented.
- What was fixed or newly verified for the failed rubrics.

Clearly distinguish actual completed work from pending verification.

### C. Architecture and execution

Explain the pipeline steps and their artifact relationships.

Include practical local execution instructions compatible with my existing Mac/Miniforge setup. Do not replace working environment instructions with generic instructions.

### D. Nine-rubric verification table

Create a table with these columns:

| Rubric | Reviewer concern | What was checked or fixed | Actual evidence | Screenshot filename | Direct link | Status |

Include all nine rubrics in order.

Use only these status values:
- `Verified`
- `Fixed — pending verification`
- `Pending manual W&B verification`
- `Blocked`
- `Not applicable`

Do not mark a rubric verified just because code exists or README text claims it works.

### E. Detailed verification for each rubric

For every rubric include:
1. The original issue.
2. What the existing implementation already did correctly.
3. What needed correction or further verification.
4. Exact commands or W&B steps.
5. Actual results, including run IDs, artifact versions, and metrics where verified.
6. Screenshot to capture.
7. Direct link to the evidence.

### F. Hyperparameter experiment results

Include the verified experiment table with at least three distinct successful configurations, if available.

Include the selected winning configuration and explain why it was chosen using the actual validation metric.

### G. Model validation and test results

Include actual validation and test MAE/R², and discuss the comparison without overstating generalization.

Clearly identify the model artifact and held-out dataset versions used.

### H. Release testing

Document release 1.0.0 and 1.0.1 separately.

Include exact commands, actual outcomes, GitHub release links, and W&B run links.

Explain why the initial failure is expected and how the next release addresses it, but only after confirming the actual execution.

### I. Screenshot evidence checklist

Create an explicit checklist showing exactly which screenshots I must capture, where to find them, what should be visible, and what rubric each screenshot supports.

Use this exact suggested folder:

```text
evidence/
```

Use these filenames:

| Filename | Screenshot to capture | Where to capture it | What must be visible | Rubric |
|---|---|---|---|---|
| `01_reference_alias.png` | `clean_sample.csv` artifact alias | W&B → Artifacts → `clean_sample.csv` → selected version | Version ID and `reference` alias; show `latest` too if relevant | 1 |
| `02_trainval_artifact.png` | Training/validation artifact | W&B → Artifacts → `trainval_data.csv` | Artifact version, producer run, metadata | 2 |
| `02_test_artifact.png` | Test artifact | W&B → Artifacts → `test_data.csv` | Artifact version, producer run, metadata | 2, 6 |
| `02_split_execution.png` | Data-splitting execution | W&B → Runs → split run | Successful status, configuration, test size, logged outputs | 2 |
| `03_model_artifact.png` | Model export artifact | W&B → Artifacts → `random_forest_export` | Artifact type, version, producer run | 3 |
| `03_model_load_success.png` | Local model-loading test | Cursor terminal | Successful `mlflow.sklearn.load_model` output | 3 |
| `03_model_prediction.png` | Local prediction test | Cursor terminal | Successful prediction output without exposing secrets | 3 |
| `04_hyperparameter_runs.png` | Experiment run comparison | W&B → Runs → filter training runs | At least three successful runs with different configurations and validation metrics | 4 |
| `05_prod_model_alias.png` | Best model alias | W&B → Artifacts → `random_forest_export` | `prod` alias attached to the verified winning version | 5 |
| `06_validation_metrics.png` | Validation metrics | W&B → best training run | Validation MAE and R² | 6 |
| `06_test_metrics.png` | Test metrics | W&B → test evaluation run | Test MAE and R² and associated model/test artifact versions | 6 |
| `07_complete_pipeline_lineage.png` | Artifact lineage | W&B → model artifact → Lineage | Readable upstream/downstream lineage and producer runs | 7 |
| `08_release_1_0_0_expected_failure.png` | Initial release test | Cursor terminal or W&B run logs | Release 1.0.0, sample2, and the expected `test_proper_boundaries` failure | 8 |
| `09_release_1_0_1_success.png` | Fixed release execution | Cursor terminal or W&B run logs | Release 1.0.1, sample2, successful execution | 9 |
| `09_six_tests_passed.png` | Data-check results | Cursor terminal or W&B run logs | All six tests passed | 9 |
| `09_new_model_artifact.png` | New model from fixed release | W&B → Artifacts → `random_forest_export` | New version and the producing release run | 9 |

For each screenshot, document:
- Whether it is mandatory or recommended supporting evidence.
- The exact navigation steps.
- What information the screenshot must show.
- Which rubric it supports.
- The relevant W&B or GitHub link.

Screenshots must be genuine captures of the actual interface or terminal. Never generate, edit, or fabricate screenshots as evidence.

Do not add screenshots to GitHub unless I approve. Keep them locally in `evidence/` initially.

### J. Final resubmission checklist

Create a final checklist showing what must be completed before I resubmit to Udacity.

Separate:
- Tasks Cursor can complete locally.
- Tasks that require W&B access or manual UI verification.
- Tasks requiring my approval because they change external W&B aliases or GitHub releases.
- Screenshots I still need to capture.
- Direct links I need to paste into the Udacity submission.

### K. Known limitations and pending evidence

Clearly document any W&B operation, remote execution, or external verification that Cursor could not perform.

Give me exact manual steps to complete it. Never hide a failed command or claim a successful remote operation that was not actually completed.

## 5. Screenshot and link instructions must be especially clear

I do not want a README that simply says "take screenshots".

For each screenshot, explicitly tell me:

- Open which website or application.
- Navigate to which menu, tab, or artifact.
- Select which run or artifact version.
- What needs to be visible in the screenshot.
- Which filename to use.
- Which direct URL to save alongside it.
- Which failed rubric it helps prove.

Use real, working links wherever they can be verified.

For links that cannot be determined automatically, write a clear placeholder such as:

`[ADD VERIFIED W&B RUN URL AFTER EXECUTION]`

Never invent an artifact version, run ID, metric, or URL.

## 6. Code modification rules

- Fix a real code defect only when inspection or execution identifies one.
- Avoid unnecessary refactoring.
- Preserve existing working components and interfaces.
- Preserve all six data-check tests unless a genuine test defect is demonstrated.
- Preserve the original release tags `1.0.0` and `1.0.1`.
- Do not change the successful model configuration merely to make documentation look better.
- Do not hardcode W&B API keys or credentials.
- Do not commit local credentials, `.env` files, or generated model files.
- Do not change W&B `reference` or `prod` aliases without my approval.
- Do not push commits, create tags, publish releases, or upload screenshots without my approval.

## 7. Execution and final reporting

Work in this order:

1. Inspect the repository and existing Git state.
2. Create an initial audit of all nine failed rubrics.
3. Identify which are code defects and which are evidence/verification gaps.
4. Fix genuine code defects with minimal changes.
5. Run available local tests.
6. Run the required pipeline/model/release checks where practical.
7. Check W&B artifacts, aliases, runs, and lineage wherever access permits.
8. Create `RUBRIC_REMEDIATION_README.md`.
9. Review the README for accuracy, completeness, working links, exact commands, and screenshot instructions.
10. Check the final Git diff and confirm that existing user changes have been preserved.

At the end, provide me with:

**1. Files changed**
List every created or modified file.

**2. Code fixes**
Explain exactly what was fixed and why.

**3. Rubric status**
Give a table covering all nine rubrics and their actual status.

**4. Commands executed**
List the commands that really ran and whether they passed or failed.

**5. W&B verification**
List actual artifact versions, aliases, run IDs, metrics, and lineage results that you could verify.

**6. Remaining manual actions**
Tell me precisely which W&B operations and screenshots I must complete myself.

**7. README**
Confirm that `RUBRIC_REMEDIATION_README.md` was created and summarize its contents.

**8. Git status**
Show the final changed-file list and confirm that no commit, push, tag, release, or external alias change was performed without approval.

The objective is not merely to make the project look complete. The objective is to make all nine failed rubric items genuinely verifiable by a Udacity reviewer using reproducible execution results, correct artifact links, and authentic screenshots.