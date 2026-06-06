# Extracting Natural-Language Paragraphs

This step converts the **selected modules from Step 1 (module selection)** into **natural-language paragraphs** that will be used as input for the final LLM inference.

In other words:

> For each ADM2 region, we summarize all relevant proxy values (NL, air, POI, landuse, etc.) into a **single descriptive paragraph**.

These paragraphs become the **prompt context** for predicting the target socio-economic indicators.

---

## 1. Overview

- Input:
  - Country code (e.g., `KR`, `HU`, `PRK`, …)
  - Target variable (e.g., `GRDP`, `HER`, `ELP`, etc.)
  - Selected modules from Step 1 (NL, POI, air, landuse, etc.)
  - Precomputed proxy files (`csv` / `json`) for each module

- Output:
  - For each ADM2 region, a **natural-language paragraph** describing:
    - Nighttime lights
    - Air quality
    - POI distribution
    - Population / landuse structure
    - Etc., depending on which modules were selected

These paragraphs are stored in a format that can be directly passed to the LLM in the final inference stage.

---

## 2. Preprocessing Requirements
- Modules like **NL**, **address**, **area** will be calculated while running `2 - extract_paragraph.py` or `geosee extract-paragraph`.
- Modules like **POI** and **air** must already be computed and saved into the `proxy` directory as **CSV or JSON** files.
> If these preprocessed proxy files are missing, `extract_paragraph` will not be able to build complete descriptions.



---

## 3. How to Run

Use either the compatibility script:

```bash
python "2 - extract_paragraph.py"
```

or the package CLI:

```bash
geosee --config config/local.ini extract-paragraph \
  --selection selected_modules/KOR_16_GRDP_gpt-5-mini.json \
  --output extracted_paragraphs/KOR_16_gpt-5-mini_GRDP_2021_paragraph_output.csv
```

The script will:

1. Load the selected modules for the specified country/target.
2. Load all corresponding proxy files from the `proxy` directory.
3. Construct **one paragraph per ADM2** using the LLM.
4. Save the final paragraphs for later use in the inference step.

---

If `--selection` or `--output` is omitted, GeoSEE 2026 derives defaults from
`config/local.ini`, including `arcgis.ccode` and `arcgis.timeline`.

## 4. Configuration Files (`config/*.ini`)

The pipeline relies on `.ini` config files to control:

- Target **country**
- **Timeline / year** (or time range)
- **Zoom level** (e.g., zl14 / zl16)
- Directory paths:
  - Raw imagery
  - Proxy data
  - Output folders
- Miscellaneous model / runtime options

These config files are stored in the `config` folder.

### Key Notes

- Use `config/local.ini` for machine-specific keys and paths.
- `config/example.ini` is the checked-in template.
- Older per-task config files can still be used with `--config`.
- Some legacy/reference scripts load the config file repeatedly inside internal loops.
- If you:
  - Start `extract_paragraph` once, and then  
  - Modify the config while it is still running,  
  then the **running process may start following the updated config**, which can lead to inconsistent behavior.

---

## 5. Running in Parallel (Important Warning)

When running `extract_paragraph` **in parallel** (e.g., multiple countries or multiple targets at once):

- **Do NOT** share a single config file across all processes.
- Instead:
  - Create **separate config files** (e.g., `kr_grdp.ini`, `kr_her.ini`, `hu_grdp.ini`, …).
  - Start each parallel job with its own `--config`.

This avoids:

- Race conditions
- Inconsistent settings
- Cross-contamination between different jobs

---

## 6. Output

For each ADM2 region, you obtain a **final natural-language paragraph** that:

- Encodes all relevant proxies selected in Step 1.
- Is tailored to the country and target variable.
- Is ready to be used as input to the final **LLM-based inference** step.

These paragraphs form the **core textual representation** linking structured proxies to the target socio-economic indicators.
