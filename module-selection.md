# Module Selection

The **first step in the GeoSEE inference pipeline** is **module selection**.  
Given a target **country** and **socio-economic indicator** (e.g., GRDP, HER, ELP), we ask an LLM:

> “Which existing GeoSEE modules are most relevant for predicting this indicator?”

The LLM chooses from currently available modules (NL, air, POI, landuse, etc.), and the selected subset is then used in downstream inference.

---

## 1. Overview

- Goal: **Automatically select a subset of proxy modules** that are useful for predicting a given target variable in a given country.
- Method:
  1. Provide the LLM with:
     - A description of the **target indicator**  
     - A description of all **available modules/proxies**
  2. Ask the LLM to choose which modules to use.
  3. Repeat this multiple times to stabilize the decision.
  4. Keep only modules that appear frequently enough.

---

## 2. Stability via Repeated Queries

To increase robustness, the pipeline:

- Asks the LLM **10 times** about which modules to select.
- For each run, it records the selected modules.
- After all 10 runs, it aggregates the frequencies.

**Rule:**

- Any module that appears in **≤ 1/4** of the runs (i.e., **2 or fewer out of 10**) is **discarded**.
- The remaining modules are considered **stable and selected** for that specific country–indicator combination.

This reduces the impact of noisy or inconsistent LLM outputs.

---

## 3. How to Run

Use either the compatibility script:

```bash
python "1 - module_selection.py"
```

or the package CLI:

```bash
geosee select-modules \
  --model gpt-5-mini \
  --country "South Korea" \
  --target GRDP \
  --output selected_modules/KOR_16_GRDP_gpt-5-mini.json
```

Steps:

1. Check `config/local.ini`.
2. Set the **target**:
   - Country (e.g., `KR`, `HU`, `PRK`, …)
   - Indicator (e.g., `GRDP`, `HER`, `ELP`, `population`, etc.)
3. Configure the **LLM client & API keys**:
   - OpenAI API
   - Other providers can still be used through legacy/reference code as needed.
4. Run the script or CLI command.

The command will:

- Prompt the LLM 10 times.
- Collect and summarize the module selection results.
- Apply the stability rule (1/4 frequency threshold).

---

## 4. API Keys and Clients

GeoSEE 2026's packaged path uses the OpenAI client by default. Legacy/reference
code can still be adapted for multiple platforms:

- **Azure OpenAI**
- **Hugging Face**
- **OpenAI** (direct)

You need to:

1. Insert your API key into the appropriate config block (e.g., environment variable or config cell).
2. Initialize the client object for the platform you want to use.
3. Make sure **keys are not committed to Git** (keep them in local config / `.env`).

---

## 5. Outputs and Manual Fixes

All results are stored under:

- `selected_modules/`

Typically, for each country–indicator pair, you will get a file summarizing:

- Selected modules
- Selection frequency across 10 runs
- Optional explanations from the LLM

> ⚠ **Important:**  
> Because the LLM is free-form, sometimes:
>
> - **Class names** may be slightly off (typos, variations).
> - **Module names** may not exactly match internal code names.
>
> This is more likely when using **weaker LLMs**.

Therefore:

- Always **inspect the outputs** in `selected_modules/`.
- Manually correct any:
  - Misspelled class names
  - Inconsistent module IDs
  - Non-existent modules that the LLM hallucinated

Once cleaned, the module selection results are ready to be used in the subsequent inference steps.
