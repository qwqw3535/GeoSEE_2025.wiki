# Sentinel-2 (Google Earth Engine) Module

This module downloads **Sentinel-2 zl14 (~10 m)** imagery for the target regions using **Google Earth Engine (GEE)** and prepares it for downstream GeoSEE preprocessing.

---

## 1. Overview

- Sentinel-2 surface reflectance (SR) imagery is available **for free** via **Google Earth Engine**.
- Sentinel-2 has ~3-day revisit time.
- For a given target **year**, this pipeline typically uses the **next year’s March–June imagery** and takes the **median**:
  - Example:
    - To estimate conditions for **2021**, use images from **2022-03-01 to 2022-06-30**
    - To estimate **2022**, use **2023-03-01 to 2023-06-30**, etc.

This helps reduce cloud contamination and captures stable seasonal patterns.

---

## 2. Using the `giseconteam` Account (Recommended if Available)

If you have access to the **`giseconteam`** GEE account:

1. Go to: <https://code.earthengine.google.com/>
2. Open the script:

   ```text
   users/giseconteam/slum_lst/sentinel_download_all
   ```

3. Configure:
   - `region` name (and/or asset)
   - Target `year`–to–date mapping (via the `Dates` object)
4. Upload the target shapefile (AOI) as a **GEE asset**.
5. Run the script.

GEE will export **multiple GeoTIFF files** to **Google Drive**, organized by region/year folders.

---

## 3. If You Do NOT Have `giseconteam` Access

If you do not have access to the shared account, you can still run the download pipeline:

1. Open **Google Earth Engine Code Editor**:  
   <https://code.earthengine.google.com/>
2. Create a new script.
3. Import your AOI shapefile(s) as assets (e.g., `table1`, `table2`, …).
4. Paste the code below into the editor.
5. Modify:
   - `Dates`
   - `assets`
   - `regionId` (if needed)
   - Asset paths/variables to match your environment.
6. Run the script to export TIFFs to your Google Drive.

---

## 4. Post-Processing on the Server

After exporting GeoTIFFs to **Google Drive**:

1. **Move the TIFF files** from Google Drive to your server.
2. Run the **image preprocessing pipeline** in `image_preprocess_gee`:

   - **Step 1:** Merge multiple TIFFs into a single composite.
   - **Step 2:**  
     - Clip the lower and upper **2%** of pixel values.  
     - Rescale to **0–255** using percentiles (contrast stretching).  
     - Reproject if needed.
   - **Step 3:** Cut the processed composite into **PNG tiles**.

> ⚠️ **Important:** Steps 2 and 3 are **CPU-intensive and memory-heavy**.  
> It is strongly recommended to run them on a server with **sufficient CPU and RAM**, not on a small local machine.

---

## 5. Example GEE Script

Below is an example script to:

- Mask clouds in Sentinel-2 SR imagery
- Aggregate median composites for specified date ranges
- Export RGB bands (`B4`, `B3`, `B2`) as GeoTIFFs at **10 m** resolution

You can adapt this to your own regions, years, and asset names.

```javascript
/**
 * Function to mask clouds using the Sentinel-2 QA band
 * @param {ee.Image} image Sentinel-2 image
 * @return {ee.Image} cloud masked Sentinel-2 image
 */

/**
 * Sentinel-2 SR 구름 마스킹
 */

function maskS2clouds(image) {
  var qa = image.select('QA60');
  var cloudBitMask  = 1 << 10;
  var cirrusBitMask = 1 << 11;
  var mask = qa.bitwiseAnd(cloudBitMask).eq(0)
               .and(qa.bitwiseAnd(cirrusBitMask).eq(0));
  return image.updateMask(mask).divide(10000);
}

/** 기간 설정 */
var Dates = {
  // '2024':['2024-03-01','2024-06-30'],
  // '2018':['2018-03-01','2018-06-30'],
  // '2025':['2025-09-01','2025-10-28'],
  // '2019':['2019-03-01','2019-06-30'],
  // '2020':['2020-03-01','2020-06-30'],
  // '2021':['2021-03-01','2021-06-30'],
  '2021':['2022-03-01','2022-06-30'],
  '2022':['2023-03-01','2023-06-30'],
  '2023':['2024-03-01','2024-06-30'],
  '2024':['2025-03-01','2025-06-30'],
  // '2025':['2025-09-01','2025-10-30'],
};

/** 시각화 및 컬렉션 */
var rgbVis = {min: 0.0, max: 0.3, bands: ['B4','B3','B2']};
var image_SR = ee.ImageCollection('COPERNICUS/S2_SR_HARMONIZED');

/**
 * 1) 여기에 Imports로 불러온 자산 변수명들을 넣어주세요.
 *    (예시: table1, table2, ... table10)
 *    각 자산은 FeatureCollection(폴리곤/라인/포인트) 테이블이라고 가정합니다.
 */
var assets = [
    // table, table2, table3, table4, table5,
    //   table6, table7, table8, table9, table10
    table13,
    // table12
    // table14
];

/** 2) 각 자산에 대해 반복 */
assets.forEach(function(fc, idx) {
  // (A) 자산 ID의 마지막 토큰 추출 (예: users/you/folder/texas → "texas")
  //     description은 클라이언트 문자열이어야 하므로 getInfo()로 가져옵니다.
  var sysId   = ee.String(fc.get('system:id')).getInfo(); // ex) "users/you/folder/texas"
  var regionId = 'PRK';                  // ex) "texas"

  // (B) AOI 만들기 (모든 feature를 dissolve)
  var aoi_merged = ee.FeatureCollection(fc).geometry().dissolve();
  Map.centerObject(aoi_merged);
  Map.addLayer(aoi_merged, {}, 'AOI_' + sysId);

  // (C) 년도별 반복
  for (var d in Dates) {
    var start = Dates[d][0];
    var end   = Dates[d][1];

    var temp_sr = image_SR
      .filterBounds(aoi_merged)
      .filterDate(start, end)
      .filter(ee.Filter.lt('CLOUDY_PIXEL_PERCENTAGE', 10))
      .map(maskS2clouds)
      .median()
      .clip(aoi_merged);

    Map.addLayer(temp_sr, rgbVis, sysId + '_SR_' + d);

    // 연도별 고유 폴더명 생성 (예: KOR_zl14_2019)
    // var folderName = regionId;
    var folderName = regionId + d;

    Export.image.toDrive({
      image: temp_sr.select('B4','B3','B2'),
      description: regionId + '_' + d,  // 파일 설명/이름 prefix
      // description: regionId + '_SR_' + d,
      folder: folderName,               // 연도별 다른 폴더로
      fileFormat: 'GeoTIFF',
      scale: 10,
      crs: 'EPSG:4326',
      maxPixels: 1e13,
      region: aoi_merged
    });
  }
});
```

This script can be used as a template and adapted for different countries, regions, and years in the GeoSEE imagery pipeline.
