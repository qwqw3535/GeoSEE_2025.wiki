# GeoSEE 2026 Refactor Runbook (English)

This page documents the refactored **GeoSEE_2026** repository.

- Source repository: https://github.com/donggyu-lee1/GeoSEE_2026
- Legacy/wiki repository: https://github.com/donggyu-lee1/GeoSEE_2025/wiki

GeoSEE 2026 keeps the legacy 0-3 workflow, but the code is now organized as a Python package under `src/geosee/`. The numbered root scripts are compatibility entry points.

## 1. Installation

```bash
git clone https://github.com/donggyu-lee1/GeoSEE_2026.git
cd GeoSEE_2026
bash scripts/setup_env.sh
micromamba activate geosee
```

If `config/local.ini` does not exist, `scripts/setup_env.sh` creates it from `config/example.ini`. Put API keys and local path overrides in `config/local.ini`. This file is intentionally ignored by Git.

Validate the configuration with:

```bash
python -m geosee.cli --config config/local.ini validate
```

## 2. Main Workflow

### Step 0. GeoJSON preprocessing

Build geometry/location artifacts from an ADM boundary GeoJSON.

```bash
python 0_preprocess.py \
  --config config/local.ini \
  --ccode PRK \
  --input-geojson preprocessing/PRK.geojson
```

Default outputs:

```text
preprocessing/{ccode}.geojson
preprocessing/{ccode}.pkl
data/proxy/{ccode}_loc.pickle
data/proxy/{ccode}_geom.pickle
```

### Step 1. Module selection

Ask the LLM which proxy modules should be used for a target variable.

```bash
python 1_module_selection.py \
  --config config/local.ini \
  --ccode PRK \
  --target GRDP \
  --model gpt-5-mini
```

Default output:

```text
selected_modules/{ccode}_{target}_{model}.json
```

The schema is legacy-compatible:

```json
{"s_modules": ["get_address(Loc)", "get_area(Loc)"]}
```

### Step 2. Paragraph extraction

Use selected modules and proxy data to build one natural-language paragraph per area.

```bash
python 2_extract_paragraph.py \
  --config config/local.ini \
  --ccode PRK \
  --timeline 2019 \
  --zoom-level 14 \
  --target GRDP \
  --model gpt-5-mini
```

Default output:

```text
extracted_paragraphs/{runtime_ccode}_{timeline}.csv
```

CSV schema:

```text
area_id,desc
```

To process only specific areas:

```bash
python 2_extract_paragraph.py ... --area-ids PRK.4.7_1 PRK.4.5_1
```

### Step 3. LLM inference

Predict a target variable from paragraphs and evaluate against labels.

```bash
python 3_inference.py \
  --config config/local.ini \
  --ccode PRK \
  --timeline 2019 \
  --target-var GRDP \
  --model gpt-5-nano \
  --paragraphs extracted_paragraphs/NK/PRK_GRDP_PRK_adm2_2019_paragraph_output.csv \
  --labels data/label/PRK_GRDP_2019.csv \
  --iterations 3
```

Default outputs are written to legacy-compatible repository folders:

```text
results/
COT_reasoning/
results_excel/
results_plot/
```

Main output files:

```text
results/{ccode}_{model}_{target_var}_{timeline}_iteration_{i}.csv
COT_reasoning/{ccode}_{target_var}_{model}_iteration_{i}.csv
results_excel/{ccode}_{model}_{target_var}_{timeline}.csv
results_plot/{ccode}_{model}_{target_var}_{timeline}_iteration_{i}.png
```

`results` schema:

```text
area_id,score,ground_truth
```

`COT_reasoning` includes the pandas index for legacy compatibility:

```text
Unnamed: 0,desc
```

`results_excel` metric columns:

```text
spearman_corr_mean
spearman_corr_std
pearson_corr_mean
pearson_corr_std
r2_mean
r2_std
test_rmse_mean
test_rmse_std
```

## 3. Inference behavior after refactoring

The refactored inference stage behaves as follows.

- It processes every `area_id` in the paragraph CSV.
- It no longer inner-joins labels and paragraphs.
- It prints a warning for area IDs found only in labels or only in paragraphs.
- Rows with labels are used for metric calculation.
- Rows without labels may still be predicted and written to `results`.
- `--targets` was removed.
- `--iter-num` was removed.
- `--iterations` controls the number of repeated runs. The default is 3.
- Iterations run sequentially.
- Progress is displayed with `tqdm`.
- Empty LLM responses or numeric parse failures are saved as `score=-1`, matching legacy behavior.

## 4. Default input/output paths

`--paragraphs`, `--labels`, and `--output-dir` are optional.

Defaults:

```text
--paragraphs  extracted_paragraphs/{ccode}_{target_var}_{timeline}.csv
--labels      data/label/{ccode}_{target_var}.csv
--output-dir  .
```

With `--output-dir .`, outputs are created under the repository root in `results/`, `COT_reasoning/`, `results_excel/`, and `results_plot/`.

## 5. Standalone proxy extraction

To inspect proxy values for one area:

```bash
python extract_proxy.py \
  --config config/local.ini \
  --ccode KOR_16 \
  --timeline 2021 \
  --zoom-level 16 \
  --area-id 26110 \
  --image-dataset-name KOR_16_18966
```

The default output directory is `data/proxy`.

## 6. Sentinel satellite preprocessing

Sentinel/GEE TIFF preprocessing lives in a separate folder.

```text
sentinel_preprocess_codes/
  01_merge_tiffs.py
  02_normalize_tiffs.py
  03_generate_tiles.py
  04_copy_tiles_to_adm2.py
  run_all.py
```

Run-all example:

```bash
python sentinel_preprocess_codes/run_all.py \
  --raw-tif-dir /path/to/gee_tiffs \
  --geojson preprocessing/PRK_14_20x10_2024.geojson \
  --output-root /path/to/output \
  --dataset-name PRK_14_20x10_2024 \
  --zoom 14 \
  --workers 16
```

Output layout:

```text
{output_root}/{dataset_name}/01_merged/merged.tif
{output_root}/{dataset_name}/02_normalized/merged.tif
{output_root}/{dataset_name}/03_tiles/merged/{z}/{x}/{y}.png
{output_root}/{dataset_name}/04_adm2/{ADM1}/{ADM2}/{y}_{x}.png
```

## 7. Shared repository cleanup policy

The shared GeoSEE_2026 repository was cleaned up for collaboration.

- Legacy/old experiment files were removed from the active tree.
- Smoke/report/evidence-generation code that was no longer used was removed.
- Generated artifacts are ignored by `.gitignore`.
- Large GeoTIFF rasters are not stored in GitHub and must be transferred separately.
- Active implementation lives in `src/geosee/` plus root compatibility scripts.

## 8. Troubleshooting

### Missing `config/local.ini`

```bash
cp config/example.ini config/local.ini
```

Then fill in API keys and local paths.

### Missing `resources/global_geotiff/`

Large rasters are not included in Git. Mount, symlink, or copy them separately on the target machine.

### Long inference runtime

LLM inference is sequential. Use `tmux` for long-running experiments.

```bash
tmux new -s geosee_infer
python 3_inference.py ...
```
