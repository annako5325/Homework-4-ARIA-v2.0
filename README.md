# ARIA v2.0 — Terrain-Integrated Impact Auditor

## 專案簡介

本專案為 ARIA（Automated Regional Impact Auditor）系統之升級版本，整合地形資料（DEM），評估避難收容所於極端降雨情境下的綜合風險。

與 Week 3 相比，本次分析新增：
- 地形因子（高程、坡度）
- 複合風險評估（河川距離 + 地形）
- DEM 空間分析（Zonal Statistics）

研究區域：花蓮縣  
座標系統：EPSG:3826（TWD97 / TM2）

---

## 分析流程

1. **資料介接**
   - 載入河川面 Shapefile
   - 將避難所 CSV 轉為 GeoDataFrame（WGS84 → EPSG:3826）
   - 載入鄉鎮界並篩選花蓮縣
   - DEM 裁切（dissolve + buffer）

2. **地形分析**
   - 計算坡度（slope）
   - 以 500m buffer 進行 zonal statistics：
     - 平均高程（mean elevation）
     - 高程標準差（terrain variability）
     - 最大坡度（max slope）

3. **風險評估**
   - 計算避難所至河川距離
   - 建立複合風險分類：
     - Extreme / High / Medium / Low

4. **視覺化**
   - DEM + hillshade + 避難所分級地圖
   - Top 10 高風險避難所 scatter plot

---

## 輸出成果

- `terrain_risk_audit.json`
- `terrain_risk_map.png`
- `ARIA_v2.ipynb`

---

# 🧠 AI 診斷日誌（AI Debug Log）

本專案在開發過程中遇到多項典型 GIS 問題，並透過逐步診斷與修正解決：

---

## 1️⃣ Zonal Statistics 回傳大量 NaN

### 問題現象
- 超過 90% 避難所 zonal stats 為 NaN

### 原因分析
- 避難所點位為全台資料
- DEM 僅裁切花蓮範圍
- 多數 buffer 未與 DEM 相交

### 解決方法
- 先以 spatial filter 過濾花蓮縣避難所：

```python
shelters_hualien = gpd.sjoin(shelters, county_boundary, predicate="within")

## 2️⃣ 地圖顯示錯位（extent 設定錯誤，實際發生）

### 問題現象
在繪製 DEM 與避難所點位疊圖時，發現：

- 避難所點位集中於圖面左上角
- 與 DEM 地形明顯錯位
- 點位未落在正確地理位置（如縱谷與海岸）

### 原因分析
問題來自 `matplotlib.pyplot.imshow()` 的 `extent` 參數設定錯誤。

### 解決方法

需將 bounds 重新排列為 imshow 所需格式：

left, bottom, right, top = dem.rio.bounds()
extent = [left, right, bottom, top]

並在繪圖時使用：

ax.imshow(dem_array, extent=extent, origin="upper")