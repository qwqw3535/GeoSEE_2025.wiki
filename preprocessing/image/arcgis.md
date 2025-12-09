# ArcGIS Imagery Module (zl16, ~2.5 m)

If you have an **ArcGIS license / API key**, you can easily download **zl16 (~2.5 m resolution)** imagery for each ADM2 region and integrate it into the GeoSEE pipeline.

---

## 1. Overview

- Uses **ArcGIS imagery services** to download **high-resolution (zl16, ~2.5 m)** images.
- Imagery is automatically **split into folders per ADM2**.
- Designed to work together with the **geometry preprocessing** step.

---

## 2. Geometry Preprocessing (ADM2-Level Shapes)

Before downloading imagery, you typically want standardized **ADM2 geometries** derived from ArcGIS:

1. Open the configuration for the preprocessing pipeline.
2. In `0-preprocess.py`, set:

   - `create_geometry = True`
   - `area_dict = True`

3. Run:

   ```bash
   python 0-preprocess.py
   ```

This step will:

- Query ArcGIS administrative boundary layers.
- Create the ADM2 geometries.
- Build an `area_dict` mapping (e.g., `area_id` → geometry / metadata) that is used later by the imagery downloader.

---

## 3. Downloading zl16 Imagery per ADM2

Once the ADM2 geometries are prepared, you can trigger **zl16 imagery downloads**:

1. In the same `0-preprocess.py` (or related config), set:

   - `create_image = True`

2. Run again:

   ```bash
   python 0-preprocess.py
   ```

This will:

- Use the ADM2 geometries generated in the previous step.
- For each ADM2 region, query ArcGIS imagery at **zl16 (~2.5 m)**.
- Download tiles/fulls such that **each ADM2 has its own folder**.

> ⏱ **Note:**  
> This process can be **very time-consuming**, especially for large countries or high zoom levels.  
> It is strongly recommended to run it on a **server** under a persistent session (e.g., using `tmux` or `screen`) so it can continue even if your terminal disconnects.

---

## 4. Configuration: ArcGIS API Key

To use this module, you must provide a valid **ArcGIS API key**.

- The key is stored in the **config file** (e.g., a YAML or JSON config used by `0-preprocess.py`).
- Set the ArcGIS API key field, for example:

  ```yaml
  arcgis:
    api_key: "YOUR_ARCGIS_API_KEY_HERE"
  ```

> ⚠️ **Security Warning:**  
> Do **not** hard-code real API keys into public repositories.  
> Use:
> - Environment variables, or  
> - A local, non-committed config file (e.g., excluded via `.gitignore`)

---

## 5. Summary

- **Step 1:** Prepare ADM2 geometries
  - `create_geometry = True`, `area_dict = True` → run `0-preprocess.py`
- **Step 2:** Download imagery
  - `create_image = True` → run `0-preprocess.py` again
- **Result:**  
  - **zl16 imagery (~2.5 m)** downloaded and organized into **ADM2-level folders**, ready for further preprocessing and integration with the GeoSEE pipeline.
