Welcome to the GeoSEE wiki.

Original paper: https://arxiv.org/abs/2406.09799

2025 ACM GoodIT: https://dl.acm.org/doi/10.1145/3748699.3749803

## GeoSEE 2026 source repository

https://github.com/donggyu-lee1/GeoSEE_2026

## GeoSEE 2026 refactor quick start

```bash
git clone https://github.com/donggyu-lee1/GeoSEE_2026.git
cd GeoSEE_2026
bash scripts/setup_env.sh
micromamba activate geosee
```

Run the compatibility scripts:

```bash
python 0_preprocess.py --config config/local.ini --ccode PRK
python 1_module_selection.py --config config/local.ini --ccode PRK --target GRDP --model gpt-5-mini
python 2_extract_paragraph.py --config config/local.ini --ccode PRK --timeline 2019 --zoom-level 14 --target GRDP --model gpt-5-mini
python 3_inference.py --config config/local.ini --ccode PRK --timeline 2019 --target-var GRDP --model gpt-5-nano --iterations 3
```

Detailed refactor runbooks:

- [[GeoSEE 2026 Refactor 실행 가이드|GeoSEE-2026-Refactor-Runbook-ko]]
- [[GeoSEE 2026 Refactor Runbook|GeoSEE-2026-Refactor-Runbook-en]]

Use `config/local.ini` for local API keys and path overrides. Generated outputs use legacy-compatible folders such as `data/proxy/`, `extracted_paragraphs/`, `results/`, `COT_reasoning/`, `results_excel/`, and `results_plot/`.
