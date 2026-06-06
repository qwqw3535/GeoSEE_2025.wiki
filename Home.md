Welcome to the GeoSEE_2026 wiki!

Refer to Sidebar for each parts.

Original paper - https://arxiv.org/abs/2406.09799

2025 ACM GoodIT -> https://dl.acm.org/doi/10.1145/3748699.3749803

## GeoSEE 2026 quick start

GeoSEE 2026 keeps the legacy numbered workflow, but the repository is now an
independently runnable Python package with repo-relative paths.

```bash
cd GeoSEE_2026
bash scripts/setup_env.sh
```

After setup, run either the compatibility scripts:

```bash
python "0 - preprocessing.py"
python "1 - module_selection.py"
python "2 - extract_paragraph.py"
python "3 - inference.py"
```

or the installed CLI:

```bash
geosee preprocess
geosee select-modules
geosee extract-paragraph
geosee infer
```

Use `config/local.ini` for local API keys and path overrides. If it does not
exist, `scripts/setup_env.sh` creates it from `config/example.ini`.
