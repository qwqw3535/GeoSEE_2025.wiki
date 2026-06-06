# Installation Guide

This project uses **micromamba/conda-style environments** to manage dependencies.
For GeoSEE 2026, the recommended path is the repository setup script, which
creates the environment from **`GeoSEE.yml`**, installs the package in editable
mode, creates `config/local.ini` if needed, and validates the configuration.

## 1. Recommended Setup

Run:

```bash
cd GeoSEE_2026
bash scripts/setup_env.sh
```

Then activate the environment:

```bash
micromamba activate geosee
```

The environment name can be changed with:

```bash
GEOSEE_ENV_NAME=my_geosee_env bash scripts/setup_env.sh
```

## 2. Manual Setup

If you do not use the setup script, create the environment and install the
package manually:

```bash
micromamba create -y -n geosee -f GeoSEE.yml --channel-priority flexible
micromamba activate geosee
python -m pip install -e .
cp config/example.ini config/local.ini
geosee validate
```

Edit `config/local.ini` for API keys and local paths before API-backed runs.
`config/local.ini` is intentionally ignored by Git.

## 3. Run the Pipeline

GeoSEE 2026 supports both the legacy numbered scripts and the package CLI.

Compatibility scripts:

```bash
python "0 - preprocessing.py"
python "1 - module_selection.py"
python "2 - extract_paragraph.py"
python "3 - inference.py"
```

Equivalent CLI commands:

```bash
geosee preprocess
geosee select-modules
geosee extract-paragraph
geosee infer
```

Smoke test:

```bash
bash scripts/run_smoke.sh
```

## 4. Large Raster Files

Large GeoTIFF rasters under `resources/global_geotiff/` are not distributed
through GitHub or Git LFS. Download or transfer them separately and keep the
same repo-relative paths used by `config/local.ini`.

## 5. If GDAL Installation Fails

In some systems (especially on GPU clusters or servers), GDAL installation may fail due to binary conflicts or dependencies.

If this happens, use **two separate Conda environments**:

### (1) General workflow environment — `geosee`

- Use this for all standard GeoSEE modules.
- No need for GDAL.

### (2) Satellite imagery preprocessing environment — `sat_preprocess`

This environment is specifically for:

- Processing Google Earth Engine exported imagery  

Create it using the provided YAML:

```bash
micromamba create -y -n sat_preprocess -f Sat_preprocess.yml --channel-priority flexible
micromamba activate sat_preprocess
```

GDAL should already be included here. If not, install it:

```bash
micromamba install -c conda-forge gdal
```
