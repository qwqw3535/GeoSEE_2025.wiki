# Nighttime Lights (NL) Module

This module computes the **sum** and **average** of nighttime lights (NL) intensity for each administrative region.  
It uses annual global VIIRS-based products provided by the **Colorado School of Mines Earth Observation Group (EOG)**.

---

## 1. Overview

For each administrative unit (e.g., ADM2 / `area_id`), this module:

- Aggregates **nighttime lights intensity** from annual global TIFF rasters.
- Computes:
  - **NL_Sum** — sum of pixel values within the polygon
  - **NL_Average** — average pixel value within the polygon

These indicators serve as proxies for **economic activity, electrification, and urbanization**.

---

## 2. Data Source

The module uses **annual V2 VIIRS Nighttime Lights** products from EOG:

- Provider: **Colorado School of Mines — Earth Observation Group**
- Product: **VIIRS Nighttime Lights, Annual V2**
- Website: <https://eogdata.mines.edu/products/vnl/#annual_v2>

Due to the **very large file size of each global TIFF**,  
the data are **not included** directly in the GeoSEE GitHub repository.

You must **manually download** the annual V2 TIFFs from the EOG website and store them into `resources/global/nightlight`.

---

## 3. Resolution and Data Characteristics

- Spatial resolution: **~500 m**
- Very dark or unlit regions (e.g., rural areas, sparsely populated regions, or places with little/no electrification) may have **pixel values of zero**.
  - This is expected behavior and reflects genuine low-NL conditions rather than missing data.

When interpreting results, keep in mind:

- **NL_Sum** is sensitive to both **area** and **intensity**.
- **NL_Average** normalizes by area and is more comparable across regions of different sizes.

---

## 4. Typical Workflow


1. **Load administrative polygons** (e.g., `ADM0`, `ADM1`, `ADM2`, `area_id`).
2. Calculate as below:
   - Load the corresponding NL TIFF.
   - Clip to the target region / country.
   - For each polygon:
     - Compute the **sum** and **mean** of NL values within that polygon.
3. Save the result as a table keyed by:
   - `area_id`
   - `year`

---

## 5. Output Schema (Typical)

The NL module typically produces a table with the following fields:

- `area_id` — Stable region identifier
- `ADM0`, `ADM1`, `ADM2` — Administrative hierarchy
- `year` — Year corresponding to the NL raster
- `NL_Sum` — Sum of nighttime lights intensity within the polygon
- `NL_Average` — Mean nighttime lights intensity within the polygon

This table can be joined with other GeoSEE proxies (`air`, `population`, `GRDP`, etc.) using `area_id` and `year`.
