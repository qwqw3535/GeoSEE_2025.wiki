# Population Module

The **population module** provides population statistics at the ADM2 level and is implemented via the function:

- `get_population`

This module relies on **external statistical sources** (e.g., national statistical offices) rather than global gridded datasets.

---

## 1. Overview

The population module:

- Loads **administrative-level population data** (typically at ADM2).
- Joins these data with the standard GeoSEE administrative geometry / proxy framework.
- Produces a table that can be merged with other proxies using `area_id` and `year`.

This is designed for cases where you already have **official population statistics** from a statistical agency.

---

## 2. Input Data

Population data should be collected beforehand from official sources such as:

- National statistical offices
- Census bureaus
- Government open data portals

Once obtained and cleaned to the ADM2 level, the data should be saved as a CSV file and placed in the proxy directory:

- **Path pattern**:  
  `proxy_dir/{ccode}_population_{timeline}.csv`

Where:

- `ccode` — country code (e.g., `KR`, `HU`, `PL`, etc.)
- `timeline` — reference to the year(s) or time period (e.g., `2020`, `2000_2020`, `2019_2024`)

Example filenames:

- `KR_population_2020.csv`
- `HU_population_2015_2020.csv`

---

## 3. Expected CSV Structure (Typical)

While the exact schema can vary by implementation, a typical population CSV should include:

- `area_id` — Stable ADM2 identifier used in GeoSEE
- `ADM0`, `ADM1`, `ADM2` — Administrative hierarchy (optional but recommended)
- `year` — Year of the population statistic
- `population` — Population count for that ADM2 in the given year

Example (row-wise):

```text
area_id,ADM0,ADM1,ADM2,year,population
HU_01_001,Hungary,Region A,District X,2020,12345
HU_01_002,Hungary,Region A,District Y,2020,67890
...
```

---

## 4. Usage: `get_population`

The `get_population` function:

- Reads the country-specific CSV from `proxy_dir`.
- Aligns the data with the standard GeoSEE ADM2 framework via `area_id`.
- Returns a population proxy table that can be joined with other modules (e.g., GRDP, NL, air, POI).

By standardizing the CSV naming (`{ccode}_population_{timeline}.csv`) and including `area_id`, you can easily plug different countries’ population datasets into the same pipeline.
