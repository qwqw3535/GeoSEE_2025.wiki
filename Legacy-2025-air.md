# Air Preprocessing: Sentinel-5P + LST Proxy

This module builds an **air pollution & land surface temperature proxy** using:

- **Sentinel-5P** (`NO₂`, `SO₂`, `CO`)
- **Landsat 8/9 L2** (Land Surface Temperature, **LST**)

The script aggregates these variables to the **ADM2 / area_id** level and exports a CSV file.

---

## 1. Overview

- Uses **Sentinel-5P** to derive:
  - Tropospheric **NO₂**
  - Column **SO₂**
  - Column **CO**
- Uses **Landsat 8/9** to derive:
  - **Land Surface Temperature (LST)** in °C
- Output resolution is **polygon-level (ADM2 / area_id)**
The final CSV can be directly merged with other GeoSEE proxies using `area_id` and `year`.

---

## 2. If You Have Access to the `giseconteam` Account

If you have access to the **`giseconteam`** GEE account, you can use the preconfigured script:

1. Open the GEE script under:  
   `users/giseconteam/NorthKorea_env/LST`
2. Configure the following parameters:
   - `YEARS`
   - `EXPORT_NAME`
   - `EXPORT_FOLDER`
3. Upload your target region shapefile (`.shp` → asset) to **GEE Assets** and change the code if needed.
4. Run the script.

The output will be exported as a **CSV** to the `giseconteam` **Google Drive**, in the folder specified by `EXPORT_FOLDER`.

---

## 3. If You Do NOT Have `giseconteam` Access

If you do not have access to the shared GEE account, you can still run the module by copying and using the script below in your own **Google Earth Engine Code Editor**.

### 3.1. Configuration and Script

- Open **Code Editor**: <https://code.earthengine.google.com>
- Create a new script and paste the following code.
- Adjust:
  - `YEARS`
  - `EXPORT_NAME`
  - `EXPORT_FOLDER`
  - `ADMIN` asset path if you use a different feature collection

```javascript
/************* CONFIG *************/
var YEARS = ['2021','2022','2023','2024','2025'];
var EXPORT_NAME   = 'PRK_pinpoint_2024_proxy_2019_2025';
var EXPORT_FOLDER = 'NK_ATMOS';

// // Admin polygons
// var ADMIN = ee.FeatureCollection('projects/ee-giseconteam/assets/DPRK_Admin');


var TARGET_NAMES = []; // e.g. ['평양시','신의주시', ...]


// /************* PREP FEATURE COLLECTION *************/
// var adm = (TARGET_NAMES.length > 0)
//   ? ADMIN.filter(ee.Filter.inList('locname', TARGET_NAMES))
//   : ADMIN;

// // Standardize fields used by your downstream code
// adm = adm.map(function(f){
//   var area_id = ee.String(
//     f.propertyNames().contains('id_eqOBJEC') ? f.get('id_eqOBJEC') : f.get('system:index')
//   );
//   return f.set({
//     'area_id': area_id,
//     'ADM0'   : 'PRK_10cities',
//     'ADM1'   : f.get('ADM1'),       
//     'ADM2'   : f.get('locname')
//   });
// });

// // Add km² for reference/weights
// function addAreaKm2(fc){
//   return fc.map(function(f){
//     var a = f.geometry().area({'maxError': 1}).divide(1e6);
//     return f.set('Area_km2', a);
//   });
// }
// adm = addAreaKm2(adm);
// var aoiUnion = adm.geometry().dissolve();

/************* ADMIN from PRK_loc (schema-aware) *************/
// 0) Point to the new table
var ADMIN = ee.FeatureCollection('projects/ee-giseconteam/assets/PRK_16_pin_20x10_2024');

// 1) Which column will you filter by?
//    PRK_loc shows English names in ADM2/eng_name/loc_key.
//    If you want to filter in English, keep NAME_FIELD = 'ADM2'.
//    If you want Korean, change to whatever Korean name column you have.
var NAME_FIELD = 'adm2';     // or 'eng_name' or 'loc_key'
var ID_FIELD   = 'areaid';   // stable id in your table

// 2) Optional: filter by names
//    Example: TARGET_NAMES = ['Pyongyang City'] if ADM2 is English.
//    (Your current TARGET_NAMES is [], so it keeps all.)
var adm = (TARGET_NAMES.length > 0)
  ? ADMIN.filter(ee.Filter.inList(NAME_FIELD, TARGET_NAMES))
  : ADMIN;

adm = adm.map(function (f) {
  // area term
  var areaKm2 = ee.Algorithms.If(
    f.propertyNames().contains('weight_km2'),
    ee.Number(f.get('weight_km2')),
    f.geometry().area({'maxError': 1}).divide(1e6)
  );

  var safe = function(x, def){ 
    return ee.Algorithms.If(ee.Algorithms.IsEqual(x, null), def, x);
  };
  
  var newAreaId =
      ee.String(safe(f.get('Feature Index'), 'NA'))
        .cat(' ')
        .cat(ee.String(safe(f.get('adm1'), 'NA')))
        .cat(' ')
        .cat(ee.String(safe(f.get('adm2'), 'NA')));
  
  return f.set({
    'area_id' : newAreaId,        // stable area id
    'ADM0'    : 'PRK_16_pin_20x10_2024',
    'ADM1'    : f.get('adm1'),
    'ADM2'    : f.get('adm2'),
    'Area_km2': areaKm2
  });
});


// 4) Union geometry for imagery filtering
var aoiUnion = adm.geometry().dissolve();

/************* HELPERS *************/
// Landsat L2 scale & mask
function applyScaleFactors(image) {
  var optical = image.select('SR_B.*').multiply(0.0000275).add(-0.2);
  var thermal = image.select('ST_B.*').multiply(0.00341802).add(149.0);
  return image.addBands(optical, null, true).addBands(thermal, null, true);
}
function cloudMaskL8(image) {
  var qa = image.select('QA_PIXEL');
  var cloudShadowBitmask = (1 << 3);
  var cloudBitmask       = (1 << 4);
  var mask = qa.bitwiseAnd(cloudShadowBitmask).eq(0)
               .and(qa.bitwiseAnd(cloudBitmask).eq(0));
  return image.updateMask(mask);
}

// Build a median L8/9 composite and compute LST (°C)
function landsatComposite(start, end, region){
  var col8 = ee.ImageCollection('LANDSAT/LC08/C02/T1_L2');
  var col9 = ee.ImageCollection('LANDSAT/LC09/C02/T1_L2');
  return col8.merge(col9)
    .filterDate(start, end)
    .filterBounds(region)
    .map(applyScaleFactors)
    .map(cloudMaskL8)
    .median()
    .clip(region);
}
function lstFromComposite(img, region){
  var ndvi = img.normalizedDifference(['SR_B5','SR_B4']).rename('NDVI');
  var stats = ndvi.reduceRegion({
    reducer: ee.Reducer.min().combine({reducer2: ee.Reducer.max(), sharedInputs:true}),
    geometry: region, scale: 100, maxPixels: 1e9
  });
  var ndviMin = ee.Number(stats.get('NDVI_min'));
  var ndviMax = ee.Number(stats.get('NDVI_max'));
  var rng = ndviMax.subtract(ndviMin);
  var fv = ee.Image(ee.Algorithms.If(rng.neq(0),
           ndvi.subtract(ndviMin).divide(rng).pow(2), ee.Image(0)));
  var em = fv.multiply(0.004).add(0.986);
  var TB = img.select('ST_B10');
  return TB.expression(
    '(TB / (1 + (0.00115 * (TB / 1.438)) * log(em))) - 273.15',
    {TB: TB, em: em}
  ).rename('LST');
}

// Reduce sum & mean for ONE-BAND image over polygons; write stable names
function reduceSumMean(img, outName, fc, scale){
  return img.reduceRegions({
      collection: fc,
      reducer: ee.Reducer.sum().combine({reducer2: ee.Reducer.mean(), sharedInputs:true}),
      scale: scale,
      tileScale: 4
    })
    .map(function(f){
      // set dynamic property names WITHOUT ES6 syntax
      f = f.set(outName + '_Sum',     f.get('sum'));
      f = f.set(outName + '_Average', f.get('mean'));
      // keep only standardized columns for this step
      return f.select([
        'area_id','ADM0','ADM1','ADM2','Area_km2',
        outName + '_Sum', outName + '_Average'
      ], null, false);
    });
}

// Join two FCs by area_id, copying all properties from right into left
function joinById(left, right){
  var joined = ee.Join.inner().apply({
    primary: left, secondary: right,
    condition: ee.Filter.equals({leftField: 'area_id', rightField: 'area_id'})
  });
  return ee.FeatureCollection(joined.map(function(p){
    var l = ee.Feature(p.get('primary'));
    var r = ee.Feature(p.get('secondary'));
    return l.copyProperties(r, r.propertyNames());
  }));
}


/************* YEARLY BUILDS *************/
var SCALE_S5P = 1113; // ~1.1 km
var SCALE_L8  = 100;  // 100 m for LST

var yearlyFCs = YEARS.map(function(Y){
  var start = ee.Date(Y + '-01-01');
  var end   = ee.Date(Y + '-12-31');

  // Sentinel-5P (rename to short band names before reduction)
  var NO2 = ee.ImageCollection('COPERNICUS/S5P/OFFL/L3_NO2')
              .filterDate(start, end).filterBounds(aoiUnion)
              .median().select('tropospheric_NO2_column_number_density').rename('NO2');
  var SO2 = ee.ImageCollection('COPERNICUS/S5P/OFFL/L3_SO2')
              .filterDate(start, end).filterBounds(aoiUnion)
              .median().select('SO2_column_number_density').rename('SO2');
  var CO  = ee.ImageCollection('COPERNICUS/S5P/OFFL/L3_CO')
              .filterDate(start, end).filterBounds(aoiUnion)
              .median().select('CO_column_number_density').rename('CO');

  // Landsat → LST
  var L8  = landsatComposite(start, end, aoiUnion);
  var LST = lstFromComposite(L8, aoiUnion); // single band 'LST'

  // Per-polygon reductions
  var fcNO2 = reduceSumMean(NO2, 'NO2', adm, SCALE_S5P);
  var fcSO2 = reduceSumMean(SO2, 'SO2', adm, SCALE_S5P);
  var fcCO  = reduceSumMean(CO , 'CO' , adm, SCALE_S5P);
  var fcLST = reduceSumMean(LST, 'LST', adm, SCALE_L8);

  // Merge to one row per polygon
  var fc = joinById(fcNO2, fcSO2);
  fc = joinById(fc, fcCO);
  fc = joinById(fc, fcLST);

  return fc.map(function(f){ return f.set('year', Y); });
});

var finalFC = ee.FeatureCollection(yearlyFCs).flatten()
  .select([
    'area_id','ADM0','ADM1','ADM2','year','Area_km2',
    'NO2_Sum','NO2_Average',
    'SO2_Sum','SO2_Average',
    'CO_Sum','CO_Average',
    'LST_Sum','LST_Average'
  ], null, false);

// Preview & (optionally) draw
Map.addLayer(adm.style({color: 'red', fillColor: '00000000'}), {}, 'DPRK_Admin');

/************* EXPORT *************/
Export.table.toDrive({
  collection: finalFC,
  description: EXPORT_NAME,
  folder: EXPORT_FOLDER,
  fileFormat: 'CSV'
});
```

---

## 4. Output Schema

The exported CSV has the following columns:

```text
area_id
ADM0
ADM1
ADM2
year
Area_km2
NO2_Sum
NO2_Average
SO2_Sum
SO2_Average
CO_Sum
CO_Average
LST_Sum
LST_Average
```

- `area_id` — Stable region identifier (constructed from feature attributes)
- `ADM0`, `ADM1`, `ADM2` — Administrative hierarchy
- `year` — Year of aggregation
- `Area_km2` — Polygon area in square kilometers
- `*_Sum` — Sum of pixel values within each polygon
- `*_Average` — Mean (average) value within each polygon

These outputs can be directly joined with other proxy tables by `area_id` and `year`.
