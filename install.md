# Installation Guide

This project uses **Conda** to manage environments.  
The recommended setup is based on the provided **`geosee.yaml`** file, with optional configurations for GDAL and satellite-imagery preprocessing.

## 1. Create the GeoSEE Environment

Create the main environment using the supplied YAML file:

```bash
conda env create -f geosee.yaml
conda activate geosee
```

After activation, install **GDAL** through Conda:

```bash
conda install -c conda-forge gdal
```

## 2. If GDAL Installation Fails

In some systems (especially on GPU clusters or servers), GDAL installation may fail due to binary conflicts or dependencies.

If this happens, use **two separate Conda environments**:

### (1) General workflow environment — `geosee`

- Use this for all standard GeoSEE modules.
- No need for GDAL.

### (2) Satellite imagery preprocessing environment — `sat_preprocess`

This environment is specifically for:

- Processing Google Earth Engine exported imagery  

Create it using the provided YAML:

```bash
conda env create -f sat_preprocess.yaml
conda activate sat_preprocess
```

GDAL should already be included here. If not, install it:

```bash
conda install -c conda-forge gdal
```
