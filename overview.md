# Statistics Module

GeoSEE targets a variety of **socio-economic and demographic indicators**, collected at the **ADM2** level.  
These indicators are used for supervised learning, evaluation, and downstream economic analysis.

The statistics module provides the framework for integrating these datasets—typically obtained from national or supranational statistical agencies—into the unified GeoSEE proxy structure.

---

## 1. Target Indicators

GeoSEE supports (but is not limited to) the following ADM2-level indicators:

### **1. GRDP**  
Gross Regional Domestic Product — measures the total economic output of a region.

### **2. Population**  
Total number of residents in each administrative region.

### **3. High Education Ratio (HER)**  
Proportion of the population with **tertiary or higher education**.

### **4. Elderly Population Ratio (ELP)**  
Share of the population aged **65+**, often used to measure demographic aging.

### **5. Economic Activity Rate**  
Percentage of the working-age population participating in the labor force.

### **6. Work Accidents / Industrial Incidents**  
Counts or rates of workplace injuries or accidents.

These variables may vary by country depending on data availability.

---

## 2. Administrative Unit Alignment

GeoSEE's default target spatial unit is **ADM2**, but the actual administrative structure varies by region:

- **Europe**: Typically, **NUTS3 regions** correspond closely to ADM2  
  (e.g., counties, districts).  
- **South Korea (KR)**: Uses **Si / Gun / Gu** (시/군/구)
- **North Korea (PRK)**: Uses official ADM2 units available through curated datasets  
  (e.g., PRK_16_pin_20x10_2024)

All statistical datasets must be aligned to these ADM2 (area_id) units before use.

---

## 3. Data Sources

### **3.1. Europe**

Most regional-level socio-economic indicators are obtained from **Eurostat**.

For example:

- **GRDP (Gross Regional Product)**  
  <https://ec.europa.eu/eurostat/databrowser/view/nama_10r_3gdp/default/table?lang=en>

Other variables—education, demographics, employment, and social indicators—are also available via Eurostat’s regional datasets.

---

### **3.2. South Korea (KR)**

Statistical indicators are typically obtained through:

- **국가통계포털 (KOSIS)**
- **통계청 (Statistics Korea)**

ADM2-level indicators such as population, high-education ratio, elderly ratio, and labor force participation are available or can be derived from these sources.

---

### **3.3. North Korea (PRK)**

North Korea’s ADM2-level socio-economic statistics are **not officially published**, so GeoSEE relies on **secondary sources**, independent research, and academic estimates.

A key reference for ADM2-level **GRDP estimation (up to ~2020)** is:

**Dawool Kim (2022)**  
*Assessing regional economy in North Korea using nighttime light*,  
Asia and the Global Economy, Volume 2, Issue 3, 2022, 100046.  
ISSN 2667-1115.  
<https://doi.org/10.1016/j.aglobe.2022.100046>  
<https://www.sciencedirect.com/science/article/pii/S2667111522000238>

This study uses nighttime light data to estimate North Korea’s regional economic output and is widely cited in academic work dealing with DPRK economic geography.

GeoSEE uses data aligned with methodologies presented in this paper when constructing ADM2-level GRDP estimations for North Korea.

---

## 4. Variable Descriptions

| Variable | Description |
|---------|-------------|
| **GRDP** | Total economic output of the ADM2 region. |
| **Population** | Number of residents in the region.|
| **HER (High Education Ratio)** | Percentage of individuals with post-secondary or tertiary education. |
| **ELP (Elderly Population Ratio)** | Share of population aged 65 and above. Indicates demographic aging. |
| **Economic Activity Rate** | Labor force participation rate for the working-age population. |
| **Work Accidents** | Number or rate of workplace injuries. Usually aggregated annually. |

---

## 5. Integration into GeoSEE

All country-level statistics must be formatted into CSV files with standardized columns:

- `area_id`  
- `ADM0`, `ADM1`, `ADM2` (recommended)  
- `year`  
- One or more statistical indicators

These files are placed in the **proxy directory** and imported through the statistics module so they can be merged with other proxy datasets.

Together, these statistical indicators—combined with proxy variables such as NL, air quality, POIs, satellite imagery, and population—provide the foundation for GeoSEE’s supervised learning and economic inference.
