# Points of Interest (POI) Module

This module implements **points of interest (POI)** features for each administrative region.  
In most use cases, it answers questions like:

> “How many POIs of a specific type exist within each ADM2 region?”

Typical examples include:

- Number of **hospitals** per ADM2
- Number of **industrial complexes** per ADM2
- Lists of **named facilities** within each region

---

## 1. Overview

The POI module is designed to:

- Count or list **specific buildings / locations** within each administrative unit.
- Use different **data sources** and **processing pipelines** depending on the country.
- Produce a table that can be merged with other GeoSEE proxies keyed by `area_id` (and optionally `year`).

There are multiple implementations depending on the country and data availability.

---

## 2. OSM-Based POI Counts (v4 Countries)

For v4 countries (e.g., Hungary, etc.), the POI module uses **OpenStreetMap (OSM)** to count how many POIs of a certain **category** fall inside each ADM2 polygon.

- Example:  
  For **Hungary**, count how many **hospitals** exist in each ADM2.

The main function for this workflow is:

- `point2adm2poi` in `property.py`

### 2.1. Required Input

You must download and prepare OSM-based POI data as JSON files, and place them under `proxy_dir` with the following naming convention:

- `"{ccode}_{curr_interest}.json"`

Where:

- `ccode` — country code (e.g., `HU`, `SK`, `PL`, etc.)
- `curr_interest` — POI category of interest (e.g., `hospital`, `school`, `bank`, etc.)

Each JSON file should contain the point geometries and relevant attributes for that POI category.

### 2.2. Output (Typical)

For each ADM2 region, the `point2adm2poi` workflow produces:

- `area_id` — stable ADM2 identifier
- `ADM0`, `ADM1`, `ADM2` — administrative hierarchy
- `poi_count_<category>` — number of POIs of the specified category inside the ADM2 polygon

You can run this for multiple categories and join them into a single proxy table.

---

## 3. South Korea: Industrial Complexes

For **South Korea**, the POI proxy is based on **industrial complex data** rather than generic OSM POIs.

For each ADM2 and each year, the table typically includes:

- The **number of industrial complexes** in that ADM2
- The **total production value** of those complexes

### 3.1. Data Source and Processing

- The raw data is usually obtained as **CSV** (e.g., from official Korean statistics or government portals).
- The pipeline is **not fully modularized** in the current GeoSEE codebase:
  - You manually download the CSV.
  - Clean and process the columns.
  - Aggregate counts and totals per ADM2 (and per year if available).
  - Save the result as a proxy table (e.g., `KR_industrial_poi.csv`) keyed by `area_id`.

This table can then be merged into the main proxy dataset.

---

## 4. North Korea: Named POI Data

For **North Korea**, POI data comes from **NGII (National Geographic Information Institute)** or similar sources and is typically provided as CSV files.

- Each row corresponds to a specific POI within ADM2 boundaries.
- The goal is often to **preserve the POI names**, not just counts.

The legacy/reference script for the North Korea POI pipeline is:

- `legacy_reference/create_poi_prk.py`

### 4.1. Data Requirements

- Obtain the POI CSV from NGII (or a similar provider).
- Ensure that the CSV contains, at minimum:
  - Coordinates or geometry that can be mapped to ADM2.
  - POI **names** and (ideally) some category information.

`legacy_reference/create_poi_prk.py` processes this CSV into a proxy format, typically producing:

- `area_id`
- `ADM0`, `ADM1`, `ADM2`
- One or more columns listing:
  - Names of POIs per ADM2.
  - Optional counts or categories.

The final proxy emphasizes **textual POI names** within each ADM2, which can be very useful for qualitative or interpretability-focused analysis.

---

## 5. Summary of POI Approaches

- **OSM-based POI counts (v4 countries)**
  - Uses OSM JSON files (`{ccode}_{curr_interest}.json`) in `proxy_dir`.
  - Implemented via `point2adm2poi` in `property.py`.
  - Output: POI counts (e.g., number of hospitals per ADM2).

- **South Korea: Industrial complexes**
  - Uses CSVs for industrial complexes.
  - Not fully modularized; processed manually and aggregated to ADM2.
  - Output: counts and total production per ADM2 (and year).

- **North Korea: NGII-based POIs**
  - Uses CSV from NGII.
  - Implemented in `legacy_reference/create_poi_prk.py`.
  - Output: POI names and/or counts per ADM2.

All POI outputs are designed to be merged with other GeoSEE proxies using `area_id` (and `year` when applicable).
