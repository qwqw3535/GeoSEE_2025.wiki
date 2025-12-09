
# Airport / Port Proximity Module

This module computes the **distance from each administrative unit’s centroid** to the **nearest airport** and **nearest seaport (port)**.  
The resulting distances can be used as proxies for **accessibility, trade potential, and connectivity** in downstream analyses.

---

## 1. Overview

For each administrative region (e.g., ADM2 / `area_id`):

- Find the **nearest airport** from the global airport dataset.
- Find the **nearest port** from the global port dataset.
- Store both distances (typically in kilometers) as features that can be merged into the main GeoSEE proxy table.

---

## 2. Input Data

All required shapefiles are already included in the GeoSEE repository:

- **Repo path**: `resources/global/`
  - `resources/global/airport/` — global airport shapefiles
  - `resources/global/port/` — global port shapefiles

These layers are derived from **Natural Earth**.

### 2.1. Original Data Sources (Natural Earth)

- Ports (10m cultural vectors):  
  <https://www.naturalearthdata.com/downloads/10m-cultural-vectors/ports/>

- Airports (10m cultural vectors):  
  <https://www.naturalearthdata.com/downloads/10m-cultural-vectors/airports/>

The GeoSEE repository already contains pre-downloaded and standardized versions of these shapefiles, so you typically do **not** need to download them again.

---

## 3. Conceptual Workflow

1. **Load administrative unit polygons** (e.g., ADM2 with `area_id`).
2. **Compute centroids** for each polygon:
   - One representative point per region.
3. **Load global airports and ports** from:
   - `resources/global/airport/`
   - `resources/global/port/`
4. For each centroid:
   - Find the **nearest airport** and compute the centroid–airport distance.
   - Find the **nearest port** and compute the centroid–port distance.
5. Attach the resulting distances to each region’s attributes and export as a table keyed by:
   - `area_id`
   - (Optionally) `ADM0`, `ADM1`, `ADM2`

---

## 4. Output Schema (Typical)

The output from this module typically contains:

- `area_id` — Stable region identifier
- `ADM0`, `ADM1`, `ADM2` — Administrative hierarchy
- `dist_nearest_airport_km` — Distance (km) from region centroid to nearest airport
- `dist_nearest_port_km` — Distance (km) from region centroid to nearest seaport

This table can be merged with other proxies (air, POI, population, etc.) using `area_id`.
