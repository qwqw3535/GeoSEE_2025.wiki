# Overview: Extracting Information From Satellite Images

This module converts **raw satellite imagery** into **interpretable natural-language or numerical features** that serve as proxies for downstream GeoSEE tasks.

There are **two main pipelines**:

1. **Segmentation module** → landcover ratios (numerical proxy)  
2. **Landuse (VLM) module** → GeoChat-based vision–language interpretation (textual + numerical proxy)

Before using either pipeline, you must **download satellite imagery**.  
See the following pages:

- **[ArcGIS Imagery (zl16)](./arcgis.md)**
- **[Google Earth Engine Imagery (zl14)](./google-earth-engine.md)**

---

## 1. Segmentation Module (Landcover Ratio)

The **segmentation module** is implemented as the **landcover ratio** system in the codebase.

- Uses a **deep learning segmentation model** (TensorFlow)
- Model files are located in:  
  `trained_models/`
- Supports **8 classes** (e.g., water, vegetation, factory, residential, etc.)
- **Works ONLY with zl16 (2.5 m) imagery**  
  → On **zl14 (10 m)** imagery, performance is too low and not usable.
- Output:  
  For each image tile, the model computes the **percentage area per class**.

### How results become ADM2-level proxies

1. The segmentation model is run on **all tiles belonging to an ADM2 region**.  
2. Each tile outputs a class distribution (e.g., `{factory: 0.30, vegetation: 0.45, ...}`).
3. All tile outputs are aggregated across the ADM2 region.  
4. Final proxy:  
   - **Class-level area ratio per ADM2**
   - Example:  
     - *Pyongyang — factory: 0.30 (30%)*  
     - *Pyongyang — water: 0.05*  

### Running Segmentation

If the `image_dir` is set correctly, simply run:

```bash
python "2 - extract_paragraph.py"
```

The system will automatically:

- Load images  
- Run segmentation over all tiles with GPUs

---

## 2. Landuse Module (GeoChat VLM)

The **landuse module** uses a **Vision-Language Model (VLM)**, specifically:

- **GeoChat-7B** (based on LLaVA architecture)

### Key Characteristics

- GeoChat understands real satellite imagery and can classify ~10 types of landuse.  
- Works on **both zl14 and zl16 imagery**.
- For v4 countries, a **finetuned version** (using manual labels) was used. (https://github.com/younhyungchae/Landuse_Ratio)
- For **South Korea and North Korea**, the pipeline uses the **zero-shot base model** available on HuggingFace.

### GPU Requirements

GeoChat is a VLM → requires **high-end GPUs**:

- Recommended:
  - **NVIDIA H200**  
  - **A100 / H100 / V100-class GPUs**

The easiest way to run this module is through the **MPI-SP AICS server**.

---

## 3. Using the AICS Server (MPI-SP)

Refer to the MPI wiki:

👉 https://plex.mpi-klsb.mpg.de/spaces/AICS/pages/421003311/Accessing+MPI+Filesystems+from+External

### Requirements:

- AICS server access permission  
- Login with **Google Authenticator** (required every session)

### Running the Landuse Pipeline

Once connected:

1. Go to:

   ```
   /AICS/geosee/work
   ```

2. Check the `.sh` scripts inside the directory.  
   Modify them according to:
   - Target image directory
   - Output paths
   - Model selection
   - Batch size / GPU configuration

3. Submit jobs via `sbatch`:

   ```bash
   sbatch --account aics_h200 run_geochat_landuse.sh
   ```

4. Outputs will appear at:

   ```
   /AICS/geosee/work/Landuse_Ratio/
   ```

Each file is a **JSONL** containing VLM results for every image tile.

---

## 4. Converting Tile-Level Results → ADM2-Level Proxy

Use the notebook:

- `convert_jsonl_to_json_geojson.ipynb`

This notebook:

1. Loads the tile-level JSONL predictions  
2. Aggregates them according to ADM2 boundaries  
3. Produces the final proxy file with sum and average per class within adm2
4. In the paragraph making part, this will be converted to percentage and area per class



---

## Summary

| Module | Input Image | Method | Output |
|--------|-------------|--------|---------|
| **Segmentation** | zl16 only | DL segmentation model (8 classes) | Per-class area ratio per ADM2 |
| **Landuse (GeoChat VLM)** | zl14 or zl16 | Vision-language model | Semantic landuse categories with area & percentages |

Both modules convert satellite imagery into **interpretable structured proxies**, which complement socio-economic statistics for GeoSEE’s inference pipeline.
