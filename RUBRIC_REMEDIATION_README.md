# Rubric remediation

This file records what was checked on 28 Nov 2026 for the nine Udacity rubric items that came back as Needs Improvement. It does not replace [README.md](README.md). No MLflow pipeline step was re-run. No W&B alias was moved. Tags `1.0.0` and `1.0.1` were not changed.

Screenshots belong in `evidence/` on this machine. That folder is gitignored. Do not commit it.

Follow **Screenshot walkthrough** below for the exact page, clicks, and filename for each failed rubric. Section I is the filename index and points back here.

## Screenshot walkthrough

This is the list to follow for the nine items in [docs/project_failed_rubric_feedback.md](docs/project_failed_rubric_feedback.md). The versions match this file and [docs/manual_verify.md](docs/manual_verify.md). Rubric 9 is the exception: save `random_forest_export` **v25** from run `8c120q11`. The `v30` / `h5jmcd2y` step in `docs/manual_verify.md` is a later `main` commit (`a24b565`), so that page does not prove tag `1.0.1`.

### Before you start

1. Open a private browser window on https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb. If the page asks you to log in, open the project settings, set the visibility to public, and reload the private window.
2. Set the browser zoom to 100%.
3. Leave `mlflow run` and `scripts/run_pipeline.sh` unrun. A new run moves the `:latest` alias.
4. Save each image with `Cmd+Shift+4`, drag across the browser or Terminal window, move the file from the Desktop into `evidence/`, and rename it to the filename in that step. Leave the pixels as captured.

On 29 Nov 2026, `/tmp/nyc_airbnb_verify` was not on this machine. Leave `03_model_load_success.png` and `03_model_prediction.png` missing unless you already have that folder in another copy. Downloading the artifact again is a new W&B run and can move `:latest`.

### 1. `reference` alias

**Failed check.** The reviewer could not see the alias `reference` on the latest `clean_sample.csv`.

**Open.** https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/clean_sample/clean_sample.csv/v0

**Clicks.** Stay on **Overview**. The version selector must read **v0**. Leave v1 and v2 unselected.

**In the frame.** Version `v0` and both alias chips, `reference` and `latest`.

**Save.** `Cmd+Shift+4`, then `evidence/01_reference_alias.png`.

**Pass.** Both chips sit on v0. A page that shows only `latest`, or that shows v1 or v2, fails this rubric.

### 2. Split artifacts

**Failed check.** The reviewer could see the artifact names and could not confirm the producer run, the 0.2 test fraction, or the row counts.

Three images.

**2a. Train/validation file**

**Open.** https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/trainval_data/trainval_data.csv/v5

**Clicks.** Stay on **Overview**. Select version **v5**. v6 is the sample2 split.

**In the frame.** Version `v5` and producer run `gr50k0j7`. If a preview or metadata line shows a row count, it must read 15,200.

**Save.** `evidence/02_trainval_artifact.png`.

**2b. Test file**

**Open.** https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/test_data/test_data.csv/v5

**Clicks.** Stay on **Overview**. Select version **v5**.

**In the frame.** Version `v5` and producer run `gr50k0j7`. If a row count is on the page, it must read 3,801.

**Save.** `evidence/02_test_artifact.png`.

**2c. Split run**

**Open.** https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/gr50k0j7

**Clicks.** Open the **Overview** tab.

**In the frame.** State finished, job type `train_val_test_split`, and config `test_size` `0.2`.

**Save.** `evidence/02_split_execution.png`.

**Pass.** v5 is selected on both artifacts, both name run `gr50k0j7`, and the run config shows `test_size` 0.2. The checked row counts are 15,200 + 3,801 = 19,001.

### 3. Loadable `random_forest_export`

**Failed check.** The artifact name was visible. The reviewer did not download it or call `mlflow.sklearn.load_model`.

**3a. Artifact page**

**Open.** https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/model_export/random_forest_export/v29

**Clicks.** Stay on **Overview**.

**In the frame.** Type `model_export`, version `v29`, alias chip `prod`, and the creating run `enbqfpe1`.

**Save.** `evidence/03_model_artifact.png`.

**Pass.** The chip reads `prod` on v29, and the creating run is `enbqfpe1`.

**3b. Terminal load and prediction**

Run this only when `/tmp/nyc_airbnb_verify/model_v29` is still a directory on this Mac. That path was absent on 29 Nov 2026. When it is absent, leave the two terminal filenames missing.

Use the scikit-learn 1.7.2 interpreter from section C. The `nyc_airbnb_dev` environment is 1.9.1 and fails inside `SimpleImputer` on `predict`.

```bash
PY="/opt/homebrew/Caskroom/miniforge/base/envs/mlflow-b63611cb4589da7e1aa1384e4eb1e22c86eeb3ba/bin/python"
test -d /tmp/nyc_airbnb_verify/model_v29
```

Set `csv_path` in the script to the local `test_data.csv` v5 file that was saved with that download. The file must have 3,801 rows. Keep any `WANDB_API_KEY` out of the frame.

```bash
"$PY" - <<'PY'
import mlflow
import pandas as pd

model = mlflow.sklearn.load_model("/tmp/nyc_airbnb_verify/model_v29")
print(type(model).__name__)
print(list(model.named_steps))

csv_path = "/tmp/nyc_airbnb_verify/test_data_v5.csv"  # local v5 file; rename if needed
frame = pd.read_csv(csv_path)
print(len(frame))
X = frame.drop(columns=["price"]).iloc[:2]
print(model.predict(X))
PY
```

**In the frame.** First image: `Pipeline` and the step names `preprocessor` and `random_forest`. Second image: `3801` and the two predictions `181.1336` and `165.1172`.

**Save.** `evidence/03_model_load_success.png` and `evidence/03_model_prediction.png`.

**Pass.** The printed type is `Pipeline`, the steps are those two names, the frame length is 3,801, and the two predictions match. A one-row frame fails inside `TfidfVectorizer`. A 1.9.1 traceback is not a pass.

### 4. More than two hyperparameter runs

**Failed check.** The reviewer could not list at least three finished training jobs with different hyperparameters and validation MAE. W&B has no stable URL for a filtered run table.

**Open.** https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb

**Clicks.**

1. Left sidebar, **Runs**.
2. Filter **Job Type** to `train_random_forest`.
3. Add columns `mae`, `max_tfidf_features`, and `max_features`.

**In the frame.** At least three of these four runs, with different hyperparameter pairs:

| Run | Open this run if you need the single-run page | max_tfidf_features | max_features | Validation MAE |
| --- | --- | ---: | ---: | ---: |
| `o6zcj2pc` | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/o6zcj2pc | 10 | 0.1 | 36.28 |
| `efwr3p3j` | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/efwr3p3j | 10 | 0.33 | 33.87 |
| `sloz32wc` | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/sloz32wc | 30 | 0.1 | 36.04 |
| `enbqfpe1` | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/enbqfpe1 | 30 | 0.33 | 33.80 |

The page may show the full stored MAE (for example 33.804) instead of the rounded value.

**Save.** `evidence/04_hyperparameter_runs.png`.

**Pass.** The filter is `train_random_forest`, at least three runs are finished, and their `max_tfidf_features` / `max_features` pairs differ. The lowest MAE in this set is on `enbqfpe1`.

### 5. `prod` alias

**Failed check.** The reviewer could not see the alias `prod` on the winning `random_forest_export` version. An older note pointed at v12.

**Open.** https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/model_export/random_forest_export/v29

**Clicks.** Stay on **Overview**. This is the same page as step 3a.

**In the frame.** Version `v29` and the alias chip `prod`.

**Save.** `evidence/05_prod_model_alias.png`. Copy `03_model_artifact.png` to this name when that image already shows `prod` on `v29`.

**Pass.** The chip reads `prod` on v29. `latest` is on v30. v12 has no alias. A screenshot of v12 or of v30 fails this rubric.

### 6. Test MAE next to validation MAE

**Failed check.** The reviewer did not recompute the test metrics. The numbers below are the stored run summaries.

**6a. Validation**

**Open.** https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/enbqfpe1

**Clicks.** Open **Overview**.

**In the frame.** `mae` about 33.80 (stored 33.804) and `r2` about 0.565.

**Save.** `evidence/06_validation_metrics.png`.

**6b. Test**

**Open.** https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/q93hch9a

**Clicks.** Open **Overview**.

**In the frame.** `mae` about 33.29 (stored 33.288) and `r2` about 0.581. Include the used-artifact lines `random_forest_export:v29` and `test_data.csv:v5` when that panel is on the same screen.

**Save.** `evidence/06_test_metrics.png`.

**Pass.** The two MAE values are the ones above. They differ by about half a dollar.

### 7. Lineage

**Failed check.** The reviewer did not get a rendered Lineage graph. W&B has no separate URL for the graph image. This is the image to upload if the Udacity form asks for one.

**Open.** https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/model_export/random_forest_export/v29

**Clicks.** Click the **Lineage** tab. Leave **Files** and **Charts** unselected. Zoom the graph out until the whole chain fits.

**In the frame.** Version `v29`, alias `prod`, and this chain:

```text
sample.csv → clean_sample.csv → trainval_data.csv → random_forest_export
```

**Save.** `evidence/07_complete_pipeline_lineage.png`.

**Pass.** Those four nodes are connected in that order, the version is `v29`, and the alias chip is `prod`. `test_data.csv` may appear as a second output of the split. It is not an input to `v29`.

### 8. Release 1.0.0 fails on sample2

**Failed check.** The reviewer did not re-execute tag `1.0.0` on `sample2.csv`. The W&B **Logs** tab for this run is a one-line wandb reinit message. It does not contain `test_proper_boundaries` or `assert np.int64(1) == 0`. Save the two pages below. Submit the Logs tab only as a picture of that short console, never as the pytest failure.

**8a. GitHub release**

**Open.** https://github.com/mynamerahulkumar/UcityBuild_ml_pipeline_short_term_rental_Price/releases/tag/1.0.0

**In the frame.** Tag `1.0.0` and commit `dfd430d`.

**Save.** `evidence/08_release_page.png`.

**8b. Data-check run**

**Open.** https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/tys16ox1

**Clicks.** Open **Overview**.

**In the frame.** Job type `data_tests` and git commit `dfd430d`.

**Save.** `evidence/08_release_1_0_0_expected_failure.png`.

**Pass.** The release page shows `dfd430d` and the run overview shows the same commit with job type `data_tests`.

**Terminal, only if the scrollback still exists.** If a Terminal or MLflow log from 23 Nov 2026 still prints `test_proper_boundaries` and `assert np.int64(1) == 0` for commit `dfd430d`, save that window as `evidence/08_pytest_failure_terminal.png`. When that scrollback is gone, leave the extra file missing. Leave the release command unrun.

### 9. Release 1.0.1 trains a new model

**Failed check.** The reviewer did not re-execute tag `1.0.1` on `sample2.csv`. The tag-commit training run is `8c120q11`, artifact `v25`, validation MAE 31.90. Run `h5jmcd2y` logged `v30` from commit `a24b565`. That is later `main`. The page to skip for this rubric is https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/model_export/random_forest_export/v30 and https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/h5jmcd2y.

The **Logs** tab of the data-check run does not contain `6 passed`.

**9a. GitHub release**

**Open.** https://github.com/mynamerahulkumar/UcityBuild_ml_pipeline_short_term_rental_Price/releases/tag/1.0.1

**In the frame.** Tag `1.0.1` and commit `fb06810`.

**Save.** `evidence/09_release_page.png`.

**9b. Data-check run**

**Open.** https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/zkt33i1l

**Clicks.** Open **Overview**.

**In the frame.** Job type `data_tests` and git commit `fb06810`.

**Save.** `evidence/09_release_1_0_1_success.png`.

**9c. Training run at the tag commit**

**Open.** https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/8c120q11

**Clicks.** Open **Overview**.

**In the frame.** Job type `train_random_forest` and `mae` about 31.90 (stored 31.900).

**Save.** `evidence/09_training_run.png`.

**9d. Model from that run**

**Open.** https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/model_export/random_forest_export/v25

**Clicks.** Stay on **Overview**.

**In the frame.** Version `v25` and producer run `8c120q11`.

**Save.** `evidence/09_new_model_artifact.png`.

**9e. `prod` stays on the sample1 model**

Re-open https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/model_export/random_forest_export/v29 and confirm the **Overview** chip is still `prod`. That image is already `evidence/05_prod_model_alias.png`.

**Pytest line, only if the scrollback still exists.** Save `evidence/09_six_tests_passed.png` only from a real log that prints `6 passed` for commit `fb06810`. Otherwise leave that filename missing.

**Pass.** The release page shows `fb06810`, run `zkt33i1l` records that commit, `v25` was logged by `8c120q11` with validation MAE about 31.90, and `prod` is still on v29.

## A. Project and submission links

- **GitHub repository:** https://github.com/mynamerahulkumar/UcityBuild_ml_pipeline_short_term_rental_Price
- **Main branch:** `main` at commit `2618646` when this file was written
- **W&B project:** https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb
- **Release 1.0.0:** https://github.com/mynamerahulkumar/UcityBuild_ml_pipeline_short_term_rental_Price/releases/tag/1.0.0 (annotated tag, commit `dfd430d`)
- **Release 1.0.1:** https://github.com/mynamerahulkumar/UcityBuild_ml_pipeline_short_term_rental_Price/releases/tag/1.0.1 (annotated tag, commit `fb06810`)

These pages returned HTTP 200 on 28 Nov 2026:

| What | Link |
| --- | --- |
| `reference` and `latest` on the sample1 clean file | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/clean_sample/clean_sample.csv/v0 |
| Production model | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/model_export/random_forest_export/v29 |
| Training run that logged `v29` | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/enbqfpe1 |
| Held-out test of `v29` | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/q93hch9a |
| Sample1 split | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/gr50k0j7 |
| Tag `1.0.0` data-check run, 23 Nov 2026 | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/tys16ox1 |
| Tag `1.0.1` data-check run, 23 Nov 2026 | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/zkt33i1l |
| Training run recorded at commit `fb06810` | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/8c120q11 |

## B. Executive summary

The project trains a scikit-learn random forest to estimate nightly short-term rental prices in New York City. MLflow runs the steps, Hydra holds the configuration, and Weights & Biases stores datasets, the model export, and metrics. Source control and both releases stay on GitHub.

The pipeline steps are `download`, `basic_cleaning`, `data_check`, `data_split`, and `train_random_forest`. `test_regression_model` stays out of the default step list and is run on its own.

The reviewer could not re-open the live W&B pages. The implementation was already in place. This pass did not change component code. It downloaded existing artifacts, loaded the production model, and read stored run metadata.

Completed on 28 Nov 2026:

- `clean_sample.csv:v0` has both `reference` and `latest`. The file has 19,001 rows and no out-of-bounds listing.
- `random_forest_export:prod` is `v29`. `mlflow.sklearn.load_model` loaded it, and a two-row sample from `test_data.csv:v5` returned predictions.
- Four finished training runs on `trainval_data.csv:v5` use different `max_tfidf_features` and `max_features` values. The lowest validation MAE is 33.804 on run `enbqfpe1`.
- Run `q93hch9a` scored that same model on `test_data.csv:v5` (test MAE 33.288, R² 0.581).
- Tag `1.0.0` has no geographic filter. Tag `1.0.1` and the current `basic_cleaning` script do.

Still to capture in the browser, using **Screenshot walkthrough**:

- Rubrics 1–7: the alias, split, model, hyperparameter, metric, and **Lineage** pages. The Lineage tab on `random_forest_export:v29` is the image for the Udacity form.
- Rubrics 8 and 9: the GitHub release pages and the W&B run and artifact pages in that walkthrough.

Still pending, because it is not stored on the W&B run:

- The pytest summary for the release data checks. The stored `output.log` for those runs contains only a W&B reinit message, not `6 passed` and not `assert np.int64(1) == 0`. Capture that text only from Terminal scrollback from 23 Nov 2026. The **Logs** tab does not contain it.

`reference` and `prod` were not moved.

## C. Architecture and execution

`main.py` runs the active steps through `mlflow.run`. Hydra reads [config.yaml](config.yaml). On this Mac the development environment is Miniforge at `/opt/homebrew/Caskroom/miniforge/base`, environment `nyc_airbnb_dev`, created from [environment.yml](environment.yml). The W&B key stays in `.env` as `wandb_api_key=...` and is gitignored. [scripts/wandb_env.sh](scripts/wandb_env.sh) loads it without printing it.

| Step | Code | Reads | Writes |
| --- | --- | --- | --- |
| `download` | `components/get_data` | `etl.sample` | `sample.csv` |
| `basic_cleaning` | `src/basic_cleaning` | `sample.csv:latest` | `clean_sample.csv` |
| `data_check` | `src/data_check` | `clean_sample.csv:latest` and `clean_sample.csv:reference` | no dataset |
| `data_split` | `components/train_val_test_split` | `clean_sample.csv:latest` | `trainval_data.csv` and `test_data.csv` |
| `train_random_forest` | `src/train_random_forest` | `trainval_data.csv:latest` | `random_forest_export` |
| `test_regression_model` | `components/test_regression_model` | `random_forest_export:prod` and `test_data.csv:latest` | metrics only |

`test_size` in [config.yaml](config.yaml) is `0.2`. `val_size` is `0.2` of the train/validation file. Stratification uses `neighbourhood_group`. The random seed is `42`.

Current aliases, read from the W&B API on 28 Nov 2026:

| Artifact | Alias | Version | What it is |
| --- | --- | --- | --- |
| `clean_sample.csv` | `reference` and `latest` | `v0` | Sample1 clean file, 19,001 rows |
| `sample.csv` | `latest` | `v1` | Latest raw upload is sample2 |
| `trainval_data.csv` | `latest` | `v6` | Sample2 train/validation split, 37,141 rows |
| `test_data.csv` | `latest` | `v6` | Sample2 test split, 9,286 rows |
| `random_forest_export` | `prod` | `v29` | Sample1 model, validation MAE 33.804 |
| `random_forest_export` | `latest` | `v30` | Later sample2 export, validation MAE 31.900 |

The sample1 split that matches `prod` is `trainval_data.csv:v5` and `test_data.csv:v5`. Neither of those versions currently has `latest`.

Do not run `mlflow run . -P steps=test_regression_model` while those aliases stay as they are. That command would score the sample1 production model on the sample2 test file `v6`. The completed evaluation is run `q93hch9a`, which resolved `test_data.csv:latest` to `v5` at the time it ran.

A new `mlflow run` uploads artifacts and moves `:latest`. This verification downloaded existing files only.

Local setup, from the repository root:

```bash
export MLFLOW_CONDA_HOME=/opt/homebrew/Caskroom/miniforge/base
export CONDA_EXE="$MLFLOW_CONDA_HOME/bin/conda"
conda activate nyc_airbnb_dev
```

The production model was saved with scikit-learn 1.7.2, the pin in [src/train_random_forest/conda.yml](src/train_random_forest/conda.yml). `nyc_airbnb_dev` has scikit-learn 1.9.1. In that environment `mlflow.sklearn.load_model` returned the pipeline, and `predict` then failed with `SimpleImputer` attribute `_fill_dtype`. The successful load and prediction used an existing MLflow component environment that has scikit-learn 1.7.2 and MLflow 3.3.2:

```text
/opt/homebrew/Caskroom/miniforge/base/envs/mlflow-b63611cb4589da7e1aa1384e4eb1e22c86eeb3ba
```

## D. Nine-rubric verification table

| Rubric | Reviewer concern | What was checked or fixed | Actual evidence | Screenshot filename | Direct link | Status |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `reference` on the latest `clean_sample.csv` | API aliases and a row count of the downloaded file. Alias was not moved. | `v0` has `reference` and `latest`. 19,001 rows, 0 outside the NYC box. | `evidence/01_reference_alias.png` | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/clean_sample/clean_sample.csv/v0 | Verified |
| 2 | Split artifacts and the 0.2 test fraction | Downloaded `v5` files and read run `gr50k0j7`. | 15,200 + 3,801 = 19,001. Test fraction 0.200042. `test_size` 0.2. | `evidence/02_trainval_artifact.png`, `evidence/02_test_artifact.png`, `evidence/02_split_execution.png` | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/gr50k0j7 | Verified |
| 3 | Loadable `random_forest_export` | Downloaded `v29` and called `mlflow.sklearn.load_model`, then `predict`. | Pipeline steps `preprocessor` and `random_forest`. Two-row predictions returned. | `evidence/03_model_artifact.png`, `evidence/03_model_load_success.png`, `evidence/03_model_prediction.png` | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/model_export/random_forest_export/v29 | Verified |
| 4 | More than two hyperparameter runs | Read four finished `train_random_forest` runs from the API. | Distinct `max_tfidf_features` and `max_features`, with validation MAE and R². | `evidence/04_hyperparameter_runs.png` | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/enbqfpe1 | Verified |
| 5 | `prod` on the best validation model | Resolved `random_forest_export:prod`. Alias was not moved. | `prod` is `v29` from `enbqfpe1`, validation MAE 33.804. | `evidence/05_prod_model_alias.png` | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/model_export/random_forest_export/v29 | Verified |
| 6 | Test MAE compared with validation MAE | Read run `q93hch9a` used artifacts and summary. Did not re-run the step. | Test MAE 33.288, R² 0.581 on `test_data.csv:v5`. Validation MAE 33.804, R² 0.565. | `evidence/06_validation_metrics.png`, `evidence/06_test_metrics.png` | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/q93hch9a | Verified |
| 7 | Lineage graph | Read `used_artifacts` for `v29` and for split run `gr50k0j7`. | Chain is `clean_sample.csv:v0` to `trainval_data.csv:v5` to `random_forest_export:v29`. The same split logged `test_data.csv:v5`. The Lineage tab was not rendered. | `evidence/07_complete_pipeline_lineage.png` | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/model_export/random_forest_export/v29 | Pending manual W&B verification |
| 8 | Release `1.0.0` fails on sample2 | Read run metadata and downloaded `clean_sample.csv:v1`. Did not re-run the tag. | Run `tys16ox1` records commit `dfd430d`. It used `v1` and reference `v0`. `v1` has 46,428 rows and 1 out-of-bounds row. Pytest text is not in `output.log`. | `evidence/08_release_1_0_0_expected_failure.png` | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/tys16ox1 | Pending manual W&B verification |
| 9 | Release `1.0.1` succeeds | Read run metadata, downloaded `v2`, and identified the training run whose git commit is the tag. Did not re-run the tag. | Run `zkt33i1l` records commit `fb06810` and used `v2` (46,427 rows, 0 out of bounds). Run `8c120q11` logged `v25` with validation MAE 31.900. Pytest text is not in `output.log`. | `evidence/09_release_1_0_1_success.png`, `evidence/09_six_tests_passed.png`, `evidence/09_new_model_artifact.png` | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/zkt33i1l | Pending manual W&B verification |

## E. Detailed verification for each rubric

### Rubric 1. `reference` alias

**Original issue.** The reviewer could not confirm that the alias `reference` is attached to the latest `clean_sample.csv`.

**What was already correct.** [main.py](main.py) passes `clean_sample.csv:latest` and `clean_sample.csv:reference` into `data_check`.

**What was checked.** The W&B API on 28 Nov 2026 lists three versions. `v0` has aliases `reference` and `latest`. `v1` and `v2` have no aliases. The downloaded `v0` file has 19,001 rows, 0 rows outside longitude [-74.25, -73.50] and latitude [40.5, 41.2], and 0 prices outside [10, 350].

`v1` is the sample2 file used by the tag `1.0.0` data checks (46,428 rows, 1 outside the box). `v2` is the sample2 file used by the tag `1.0.1` data checks (46,427 rows, 0 outside the box). Moving `reference` onto `v2` would point the drift baseline at sample2 while `latest` remains the sample1 file. That alias was not moved.

**W&B steps.** Open https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/clean_sample/clean_sample.csv/v0. In the version list, `v0` must show the chips `reference` and `latest`.

**Screenshot.** `evidence/01_reference_alias.png`. Mandatory.

### Rubric 2. Data splitting

**Original issue.** The reviewer could see the artifacts and could not confirm row counts, the 0.2 fraction, or the producer run.

**What was already correct.** `data_split` calls `components/train_val_test_split` with `test_size` from `config.yaml` (`0.2`), seed `42`, and `stratify_by=neighbourhood_group`. Training reads `trainval_data.csv:latest`.

**What was checked.** Run [gr50k0j7](https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/gr50k0j7) is finished, job type `train_val_test_split`, created 23 Nov 2026. Config `test_size` is `0.2`, `random_seed` is `42`, `stratify_by` is `neighbourhood_group`, and `input` is `clean_sample.csv:latest`. The run used `clean_sample.csv:v0` and logged `trainval_data.csv:v5` and `test_data.csv:v5`. The stored log says it fetched `clean_sample.csv:latest`, then uploaded both datasets.

Downloaded row counts:

| File | Rows |
| --- | ---: |
| `clean_sample.csv:v0` | 19,001 |
| `trainval_data.csv:v5` | 15,200 |
| `test_data.csv:v5` | 3,801 |

15,200 + 3,801 = 19,001. The test fraction is 3,801 / 19,001 = 0.200042. The train/validation fraction is 0.799958. That is the `test_size=0.2` split of 19,001 rows.

`trainval_data.csv:latest` is `v6` (37,141 rows) and `test_data.csv:latest` is `v6` (9,286 rows). Those add to 46,427, which is `clean_sample.csv:v2`. They are the sample2 split, not the production split. Training run `enbqfpe1` used `trainval_data.csv:v5`.

**Screenshots.** `evidence/02_trainval_artifact.png`, `evidence/02_test_artifact.png`, and `evidence/02_split_execution.png`. All three are mandatory.

### Rubric 3. `random_forest_export`

**Original issue.** The artifact name was visible. The reviewer did not download it or call `mlflow.sklearn.load_model`.

**What was already correct.** [src/train_random_forest/run.py](src/train_random_forest/run.py) saves the pipeline with `mlflow.sklearn.save_model` and uploads a W&B artifact named `random_forest_export`, type `model_export`.

**What was checked.** `random_forest_export:v29` was downloaded. Its files are `MLmodel`, `model.pkl`, `conda.yaml`, `python_env.yaml`, and `requirements.txt`.

With scikit-learn 1.7.2 and MLflow 3.3.2:

- `mlflow.sklearn.load_model` returned a scikit-learn `Pipeline`.
- Steps are `preprocessor` and `random_forest`.
- `preprocessor` branches are `OrdinalEncoder` on `room_type`, `SimpleImputer` then `OneHotEncoder` on `neighbourhood_group`, `SimpleImputer` on the numeric columns, a date transform on `last_review`, and `TfidfVectorizer` on `name`.
- The forest has `n_estimators=100`, `max_depth=15`, and `max_features=0.33`.

`predict` on the first two rows of `test_data.csv:v5`, after dropping `price`, returned 181.1336 and 165.1172. The recorded prices for those rows are 119 and 159. A one-row frame failed with `TypeError: iteration over a 0-d array` because the name branch calls `squeeze()` on a single row. The test step scores the full test frame, which does not hit that path. Run `q93hch9a` already did that and finished.

**Screenshots.** `evidence/03_model_artifact.png` is mandatory. `evidence/03_model_load_success.png` and `evidence/03_model_prediction.png` are mandatory and must come from a real terminal. Capture the scikit-learn 1.7.2 session. Do not capture the 1.9.1 traceback as a success.

### Rubric 4. Hyperparameter runs

**Original issue.** The reviewer could not list at least three finished runs with different settings and validation MAE.

**What was already correct.** [config.yaml](config.yaml) stores the selected values `max_tfidf_features: 30` and `random_forest.max_features: 0.33`. Hydra can sweep those fields. `n_estimators` and `max_depth` stay at 100 and 15.

**What was checked.** These four runs are finished, job type `train_random_forest`, and each used `trainval_data.csv:v5`. The full table is in section F. No new sweep was launched. The 15-row table in [README.md](README.md) was not re-read run by run in this pass.

**Screenshot.** `evidence/04_hyperparameter_runs.png`. Mandatory. The filter must show at least three of these four runs.

### Rubric 5. `prod` alias

**Original issue.** The reviewer could not see the `prod` alias on the winning model version. The previous README pointed at `v12`.

**What was already correct.** Selection uses validation MAE. The winning configuration is `max_tfidf_features=30` and `max_features=0.33`.

**What was checked.** `random_forest_export:prod` resolves to `v29`. That version's only alias is `prod`. Run `enbqfpe1` logged it and has validation MAE 33.8041660214768 and R² 0.5653887296334598, the lowest MAE of the four sample1 runs in section F. Run `zyzw136a` logged the same MAE on `v12` from `trainval_data.csv:v0`. `v12` has no alias now. `:latest` is `v30`, validation MAE 31.899746277880148, trained on sample2 `trainval_data.csv:v6`. That lower MAE is a different dataset. `prod` was left on `v29`.

**Direct link.** https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/model_export/random_forest_export/v29

**Screenshot.** `evidence/05_prod_model_alias.png`. Mandatory. The chip must say `prod` on `v29`, not on `v12` and not on `v30`.

### Rubric 6. Test-set evaluation

**Original issue.** The reported test MAE had not been recomputed by the reviewer, and the default command uses `:latest`.

**What was already correct.** `test_regression_model` is commented out of the default step list. The component loads `random_forest_export:prod` and a test artifact, then logs `mae` and `r2`.

**What was checked.** Run [q93hch9a](https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/q93hch9a) is finished, job type `test_model`, created 23 Nov 2026. Its config strings are `mlflow_model=random_forest_export:prod` and `test_dataset=test_data.csv:latest`. The artifacts it actually used are `random_forest_export:v29` and `test_data.csv:v5`. Summary metrics:

| Split | Run | Artifact | MAE | R² |
| --- | --- | --- | ---: | ---: |
| Validation | `enbqfpe1` | `random_forest_export:v29` | 33.8041660214768 | 0.5653887296334598 |
| Test | `q93hch9a` | `test_data.csv:v5` | 33.288321127244785 | 0.5808443932463209 |

The test MAE is about 0.52 lower than the validation MAE. Both are near 33 dollars on a price range of 10 to 350. That gap is small relative to the error itself. It is one random 20% holdout from the same cleaned sample1 file, not a later time period, so it is evidence against a large validation overfit and it is not a broad generalization claim.

The default command was not run. Today `test_data.csv:latest` is `v6`. A version-specific command, if a future run is approved, is:

```bash
mlflow run components/test_regression_model \
  -P mlflow_model=random_forest_export:v29 \
  -P test_dataset=test_data.csv:v5
```

That command was not executed on 28 Nov 2026. Run `q93hch9a` is the executed evaluation.

**Screenshots.** `evidence/06_validation_metrics.png` and `evidence/06_test_metrics.png`. Both mandatory.

### Rubric 7. Lineage

**Original issue.** The reviewer did not get a rendered Lineage graph.

**What was already correct.** Each step calls `use_artifact` on the file it consumes, which is what W&B uses to draw lineage.

**What the API shows.**

- `gr50k0j7` used `clean_sample.csv:v0` and logged `trainval_data.csv:v5` and `test_data.csv:v5`.
- `enbqfpe1` used `trainval_data.csv:v5` and logged `random_forest_export:v29`.
- `q93hch9a` used `random_forest_export:v29` and `test_data.csv:v5`.

The data-check step consumes the clean file and the reference file and does not log another dataset. The expected graph on `v29` is:

```text
sample.csv → clean_sample.csv → trainval_data.csv → random_forest_export
```

`test_data.csv:v5` is a second output of the same split run. It is not an input to `v29`. This pass did not open the Lineage tab, so the graph itself is not marked verified.

**Screenshot.** `evidence/07_complete_pipeline_lineage.png`. Mandatory. This is the image to upload with the Udacity form.

**Direct link.** Open https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/model_export/random_forest_export/v29 and click **Lineage**. There is no separate checked URL for the graph image.

### Rubric 8. Release 1.0.0 on sample2

**Original issue.** The reviewer did not re-execute tag `1.0.0` on `sample2.csv`.

**What was already correct.** `git grep` on tag `1.0.0` finds no longitude filter in `src/basic_cleaning/run.py`. `test_proper_boundaries` in [src/data_check/test_data.py](src/data_check/test_data.py) asserts that every row is inside the NYC box. The tag was not modified. `git rev-parse --short '1.0.0^{commit}'` is `dfd430d`.

**What was checked.** Run [tys16ox1](https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/tys16ox1) was created 23 Nov 2026 at 16:04 UTC, state finished, job type `data_tests`. W&B metadata records:

- git commit `dfd430db1a74353c59e44beec72fd77a8b9ed9d8` (tag `1.0.0`)
- program `pytest`
- arguments `. -vv --csv clean_sample.csv:latest --ref clean_sample.csv:reference --kl_threshold 0.2 --min_price 10 --max_price 350`

The run used `clean_sample.csv:v1` and `clean_sample.csv:v0`. At that moment `:latest` resolved to `v1` and `:reference` resolved to `v0`. The downloaded `v1` file has 46,428 rows and 1 row outside the NYC box. The stored `output.log` is only:

```text
wandb: wandb.init() called while a run is active and reinit is set to 'default', so returning the previous run.
```

An earlier run from the same tag commit, [0o3tdnpk](https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/0o3tdnpk) (21 Nov 2026), used the same two artifact versions and has the same one-line log. The pytest failure sentence is not in either stored log. This pass did not run `mlflow run -v 1.0.0`.

**Screenshot.** `evidence/08_release_1_0_0_expected_failure.png`. Mandatory if you still have a terminal or MLflow log from 23 Nov 2026 that shows `test_proper_boundaries` and `assert np.int64(1) == 0` for tag `1.0.0`. The W&B **Logs** tab for `tys16ox1` will not show that sentence. See section K.

### Rubric 9. Release 1.0.1

**Original issue.** The reviewer did not re-execute tag `1.0.1` on `sample2.csv`.

**What was already correct.** Tag `1.0.1` (`fb06810`) filters longitude [-74.25, -73.50] and latitude [40.5, 41.2] in `src/basic_cleaning/run.py`. That filter is still present at `HEAD`. `git diff` of `src/basic_cleaning/run.py`, `src/data_check/test_data.py`, `main.py`, and `config.yaml` between `1.0.1` and `HEAD` is empty. The tag was not modified.

**What was checked.** Run [zkt33i1l](https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/zkt33i1l) was created 23 Nov 2026 at 16:05 UTC, state finished, job type `data_tests`. W&B metadata records git commit `fb06810c5c963ef78f73cdcbf3c0fc5412c501e2` (tag `1.0.1`) and the same pytest arguments as rubric 8. The run used `clean_sample.csv:v2` and `clean_sample.csv:v0`. Downloaded `v2` has 46,427 rows and 0 rows outside the NYC box. `v1` has one more row than `v2`, and that extra row is the out-of-bounds listing. The stored `output.log` is the same reinit message as rubric 8. It does not contain `6 passed`.

The training run whose git commit is the tag is [8c120q11](https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/8c120q11), created 21 Nov 2026, job type `train_random_forest`. It used `trainval_data.csv:v3` and logged `random_forest_export:v25`. Validation MAE is 31.899746277880148 and R² is 0.594355758950539. `v25` has no alias.

[h5jmcd2y](https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/h5jmcd2y) logged `random_forest_export:v30` on 23 Nov 2026 with the same validation MAE, using `trainval_data.csv:v6`. Its W&B git commit is `a24b56543062aefc36cd520fb50c936d9e01da68` and its program is `<stdin>`. That is a later commit on `main`, not a checkout of tag `1.0.1`. `v30` currently has alias `latest` only. Do not present `v30` as the model produced by `mlflow run -v 1.0.1`.

This pass did not run `mlflow run -v 1.0.1`.

**Screenshots.** `evidence/09_release_1_0_1_success.png` and `evidence/09_six_tests_passed.png` are mandatory only if a real log with `6 passed` still exists. `evidence/09_new_model_artifact.png` should be `random_forest_export:v25` from run `8c120q11`, because that is the export recorded at the tag commit.

## F. Hyperparameter experiment results

These four runs were read from the W&B API on 28 Nov 2026. All are finished. All used `trainval_data.csv:v5`. `n_estimators` is 100 and `max_depth` is 15 on every row. The settings that differ are `max_tfidf_features` and `max_features`.

| Run ID | n_estimators | max_depth | max_features | max_tfidf_features | Validation MAE | Validation R² | Status |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [o6zcj2pc](https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/o6zcj2pc) | 100 | 15 | 0.1 | 10 | 36.27732406550585 | 0.5207070287815305 | finished |
| [efwr3p3j](https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/efwr3p3j) | 100 | 15 | 0.33 | 10 | 33.86616590934521 | 0.5639304544583006 | finished |
| [sloz32wc](https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/sloz32wc) | 100 | 15 | 0.1 | 30 | 36.042413630847484 | 0.5241031195736254 | finished |
| [enbqfpe1](https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/enbqfpe1) | 100 | 15 | 0.33 | 30 | 33.8041660214768 | 0.5653887296334598 | finished |

`enbqfpe1` has the lowest validation MAE in this set. Its artifact is `random_forest_export:v29`, which carries `prod`. The same configuration is stored in [config.yaml](config.yaml). Run `zyzw136a` logged the same validation MAE on `v12` during the earlier search. `v12` is not the alias target anymore.

The older README table of 15 combinations was not rebuilt from the API in this pass. The four rows above are the runs this verification enumerated.

## G. Model validation and test results

| | Run | Version | MAE | R² |
| --- | --- | --- | ---: | ---: |
| Validation | `enbqfpe1` | `random_forest_export:v29`, trained on `trainval_data.csv:v5` | 33.8041660214768 | 0.5653887296334598 |
| Test | `q93hch9a` | `test_data.csv:v5` | 33.288321127244785 | 0.5808443932463209 |

Rounded for the submission form, validation MAE is 33.80 and test MAE is 33.29. The test error is slightly lower. The two errors sit within about half a dollar. The holdout is 20% of the same cleaned sample1 file (`clean_sample.csv:v0`, 19,001 rows), stratified on `neighbourhood_group`. That supports a claim of no large overfit to the validation slice. It does not by itself show how the model would behave on a later week of listings.

Local prediction check on 28 Nov 2026, scikit-learn 1.7.2, first two rows of `test_data.csv:v5`:

| Row | Recorded price | Prediction |
| --- | ---: | ---: |
| 1 | 119 | 181.1336 |
| 2 | 159 | 165.1172 |

Those two predictions show that `predict` returns nightly-price numbers. They are not a test-set MAE. The test-set MAE is the `q93hch9a` summary.

A one-row `DataFrame` failed inside `TfidfVectorizer` because the saved name branch squeezes a single row to a 0-d array. Score at least two rows, or the full test file, when repeating this check.

## H. Release testing

Neither release command was executed on 28 Nov 2026. Re-running them would upload new artifacts and move `:latest`. The notes below are from git metadata, the W&B API, and the downloaded clean files.

### Release 1.0.0

- **Tag:** `1.0.0`
- **Commit:** `dfd430d` (`dfd430db1a74353c59e44beec72fd77a8b9ed9d8`)
- **GitHub:** https://github.com/mynamerahulkumar/UcityBuild_ml_pipeline_short_term_rental_Price/releases/tag/1.0.0
- **Source fact:** `src/basic_cleaning/run.py` at this tag does not filter latitude and longitude.
- **W&B run:** https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/tys16ox1
- **Recorded command arguments:** `pytest . -vv --csv clean_sample.csv:latest --ref clean_sample.csv:reference --kl_threshold 0.2 --min_price 10 --max_price 350`
- **Resolved artifacts:** current file `clean_sample.csv:v1`, reference `clean_sample.csv:v0`
- **Downloaded `v1`:** 46,428 rows, 1 row outside the NYC box, 0 prices outside [10, 350]
- **Stored console:** the reinit message quoted in section E. The assertion text is not in that file.

The data problem in the file this run consumed is one out-of-bounds listing. The pytest line that reports `test_proper_boundaries` is not in the stored W&B log, so this rubric stays pending until that line is captured from a real log.

The command that would re-execute the tag, not run on 28 Nov 2026, is:

```bash
mlflow run https://github.com/mynamerahulkumar/UcityBuild_ml_pipeline_short_term_rental_Price.git \
  -v 1.0.0 \
  -P hydra_options="etl.sample='sample2.csv'"
```

### Release 1.0.1

- **Tag:** `1.0.1`
- **Commit:** `fb06810` (`fb06810c5c963ef78f73cdcbf3c0fc5412c501e2`)
- **GitHub:** https://github.com/mynamerahulkumar/UcityBuild_ml_pipeline_short_term_rental_Price/releases/tag/1.0.1
- **Source fact:** `src/basic_cleaning/run.py` at this tag drops rows outside the NYC box before `data_check`.
- **Data-check run:** https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/zkt33i1l
- **Resolved artifacts:** current file `clean_sample.csv:v2`, reference `clean_sample.csv:v0`
- **Downloaded `v2`:** 46,427 rows, 0 rows outside the NYC box. One row fewer than `v1`.
- **Stored console:** the same reinit message. `6 passed` is not in that file.
- **Training run at the tag commit:** https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/8c120q11
- **Model from that run:** https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/model_export/random_forest_export/v25
- **Validation metrics on `v25`:** MAE 31.899746277880148, R² 0.594355758950539
- **Training input:** `trainval_data.csv:v3`
- **Later export that is not the tag checkout:** `random_forest_export:v30` from run `h5jmcd2y`, commit `a24b565`, alias `latest`

`prod` remains on `v29`. The sample2 models were not promoted.

The command that would re-execute the tag, not run on 28 Nov 2026, is:

```bash
mlflow run https://github.com/mynamerahulkumar/UcityBuild_ml_pipeline_short_term_rental_Price.git \
  -v 1.0.1 \
  -P hydra_options="etl.sample='sample2.csv'"
```

## I. Screenshot evidence checklist

Save files under `evidence/`. Do not add that folder to git unless you explicitly decide to. Every image must be a capture of the W&B page, the GitHub release page, or the terminal. Do not draw or edit the evidence.

Clicks, the pass check, and the macOS capture steps are in **Screenshot walkthrough**. This table is the filename index.

| Filename | Required | Direct link | What must be visible | Rubric |
| --- | --- | --- | --- | --- |
| `01_reference_alias.png` | Mandatory | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/clean_sample/clean_sample.csv/v0 | Version `v0` and chips `reference` and `latest` | 1 |
| `02_trainval_artifact.png` | Mandatory | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/trainval_data/trainval_data.csv/v5 | Version `v5`, producer run `gr50k0j7`. Row count 15,200 when the page shows one. | 2 |
| `02_test_artifact.png` | Mandatory | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/test_data/test_data.csv/v5 | Version `v5`, producer run `gr50k0j7`. Row count 3,801 when the page shows one. | 2, 6 |
| `02_split_execution.png` | Mandatory | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/gr50k0j7 | State finished, job `train_val_test_split`, `test_size` 0.2 | 2 |
| `03_model_artifact.png` | Mandatory | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/model_export/random_forest_export/v29 | Type `model_export`, version `v29`, alias `prod`, run `enbqfpe1` | 3, 5 |
| `03_model_load_success.png` | Only if `/tmp/nyc_airbnb_verify/model_v29` is on disk | No page. Screenshot walkthrough, rubric 3b. | `Pipeline` and steps `preprocessor` and `random_forest`. No API key. | 3 |
| `03_model_prediction.png` | Only if that same local folder is on disk | No page. Screenshot walkthrough, rubric 3b. | Predictions `181.1336` and `165.1172` from two rows of `test_data.csv` v5. No API key. | 3 |
| `04_hyperparameter_runs.png` | Mandatory | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb | Runs filtered to job type `train_random_forest`. At least three of `o6zcj2pc`, `efwr3p3j`, `sloz32wc`, `enbqfpe1`, with MAE and the two hyperparameters. Single-run links are in the walkthrough. | 4 |
| `05_prod_model_alias.png` | Mandatory | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/model_export/random_forest_export/v29 | Alias `prod` on `v29` | 5 |
| `06_validation_metrics.png` | Mandatory | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/enbqfpe1 | Overview `mae` 33.804 and `r2` 0.565 | 6 |
| `06_test_metrics.png` | Mandatory | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/q93hch9a | Overview `mae` 33.288 and `r2` 0.581. Used artifacts `v29` and `test_data.csv:v5` when that panel is on the same screen. | 6 |
| `07_complete_pipeline_lineage.png` | Mandatory | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/model_export/random_forest_export/v29 | **Lineage** tab. Version `v29`, alias `prod`, chain `sample.csv` → `clean_sample.csv` → `trainval_data.csv` → `random_forest_export` | 7 |
| `08_release_page.png` | Mandatory | https://github.com/mynamerahulkumar/UcityBuild_ml_pipeline_short_term_rental_Price/releases/tag/1.0.0 | Tag `1.0.0` and commit `dfd430d` | 8 |
| `08_release_1_0_0_expected_failure.png` | Mandatory | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/tys16ox1 | Overview. Job type `data_tests` and commit `dfd430d`. The **Logs** tab does not contain the pytest assertion. | 8 |
| `08_pytest_failure_terminal.png` | Only if 23 Nov 2026 scrollback still exists | No page. Screenshot walkthrough, rubric 8. | `test_proper_boundaries` and `assert np.int64(1) == 0` for commit `dfd430d` | 8 |
| `09_release_page.png` | Mandatory | https://github.com/mynamerahulkumar/UcityBuild_ml_pipeline_short_term_rental_Price/releases/tag/1.0.1 | Tag `1.0.1` and commit `fb06810` | 9 |
| `09_release_1_0_1_success.png` | Mandatory | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/zkt33i1l | Overview. Job type `data_tests` and commit `fb06810`. The **Logs** tab does not contain `6 passed`. | 9 |
| `09_training_run.png` | Mandatory | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/8c120q11 | Overview. Job type `train_random_forest` and `mae` 31.90 | 9 |
| `09_new_model_artifact.png` | Mandatory | https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/model_export/random_forest_export/v25 | Version `v25`, producer run `8c120q11` | 9 |
| `09_six_tests_passed.png` | Only if a real pytest log still exists | No page. Screenshot walkthrough, rubric 9. | The line that reports 6 passed for commit `fb06810` | 9 |

### How to capture each file

Follow **Screenshot walkthrough**. The steps there are the ones to use. This index does not repeat them.

The tag `1.0.1` model page is https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/model_export/random_forest_export/v25 from run https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/8c120q11. Leave these two pages out of the rubric 9 images. They are the later sample2 export from commit `a24b565`:

- https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/model_export/random_forest_export/v30
- https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/runs/h5jmcd2y

[docs/manual_verify.md](docs/manual_verify.md) still lists `v30` and `h5jmcd2y` for rubric 9. This file is the list to follow.

## J. Final resubmission checklist

### Already done on this machine

- Confirmed `reference` and `latest` are both on `clean_sample.csv:v0`.
- Counted rows for `clean_sample.csv` `v0`, `v1`, and `v2`, and for the `v5` and `v6` splits.
- Loaded `random_forest_export:v29` and predicted two held-out rows with scikit-learn 1.7.2.
- Read four distinct finished training runs and the test run `q93hch9a`.
- Confirmed `prod` resolves to `v29`.
- Confirmed tag commits `dfd430d` and `fb06810`, and which W&B runs record those commits.
- Updated the submission links in [README.md](README.md) so they no longer send a reviewer to `v12` for `prod`.
- Left aliases, tags, and releases unchanged. Did not commit.

### You still do

Follow **Screenshot walkthrough**. That section is the list of pages, clicks, and filenames for all nine failed rubrics. The API check does not replace those images.

The image for the Udacity form is `evidence/07_complete_pipeline_lineage.png`, from the **Lineage** tab on `random_forest_export` v29.

### Needs your approval before anyone does it

- Moving `reference` or `prod`.
- Running `mlflow run` for either release tag, or for `steps=test_regression_model`. Both upload artifacts and move `:latest`.
- Committing, pushing, tagging, or publishing a release.
- Adding `evidence/` to the GitHub repository.

### Screenshots still to capture

Every mandatory filename in section I, by the steps in **Screenshot walkthrough**.

Leave these missing when the source is gone:

- `03_model_load_success.png` and `03_model_prediction.png`, when `/tmp/nyc_airbnb_verify/model_v29` is not on disk. It was absent on 29 Nov 2026.
- `08_pytest_failure_terminal.png` and `09_six_tests_passed.png`, when the 23 Nov 2026 pytest scrollback is gone. The W&B **Logs** tabs do not contain those lines.

### Links to paste into the Udacity submission

```text
Repository platform: GitHub
Repository URL: https://github.com/mynamerahulkumar/UcityBuild_ml_pipeline_short_term_rental_Price
W&B project: https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb
Release 1.0.0: https://github.com/mynamerahulkumar/UcityBuild_ml_pipeline_short_term_rental_Price/releases/tag/1.0.0
Release 1.0.1: https://github.com/mynamerahulkumar/UcityBuild_ml_pipeline_short_term_rental_Price/releases/tag/1.0.1
Production model: https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/model_export/random_forest_export/v29
Reference data: https://wandb.ai/dharacoding-dhara-coding/nyc_airbnb/artifacts/clean_sample/clean_sample.csv/v0
```

If the form asks for one image, upload `evidence/07_complete_pipeline_lineage.png`.

## K. Known limitations and pending evidence

1. **Lineage is not visually verified.** The API shows the producer and consumer links in section E. The **Lineage** tab still needs your screenshot. Status for rubric 7 stays `Pending manual W&B verification`.

2. **Pytest text is not in W&B.** `output.log` for `tys16ox1`, `zkt33i1l`, `0o3tdnpk`, and `163tjnrw` is a single W&B reinit line. `data_check` calls `wandb.init(..., resume=True)` inside pytest, so the pytest stdout was not stored on those runs. Rubrics 8 and 9 stay `Pending manual W&B verification` until you have a real pytest log. The downloaded files do show the data difference: `v1` has 1 out-of-bounds row and `v2` has 0.

3. **`v30` is not the tag `1.0.1` model.** It was logged by `h5jmcd2y` from commit `a24b565`. The training run recorded at commit `fb06810` is `8c120q11`, artifact `v25`.

4. **Do not re-run the default test step.** `test_data.csv:latest` is `v6`. `prod` is the sample1 model `v29`. The matching test file is `test_data.csv:v5`, already scored by `q93hch9a`.

5. **One-row prediction fails.** Use two or more rows. The full test set is what `test_regression_model` scores.

6. **Load the model with scikit-learn 1.7.2.** Version 1.9.1 in `nyc_airbnb_dev` unpickles the pipeline and then fails inside `SimpleImputer` on `predict`.

7. **The 15-combination table in README.md was not re-enumerated.** Section F is the table verified in this pass.

8. **No alias change was made.** `reference` stays on `v0` together with `latest`. `prod` stays on `v29`.

Commands actually run on 28 Nov 2026 were read-only W&B API calls, artifact downloads into `/tmp/nyc_airbnb_verify`, `mlflow.sklearn.load_model`, and `predict` on two local rows. `mlflow run` was not executed. No commit, push, tag, or release was created.
