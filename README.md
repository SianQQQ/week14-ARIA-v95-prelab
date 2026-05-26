# 第 14 週作業 — ARIA v9.5 Resilience Monitor

國立臺灣大學遙測與空間資訊分析  
第 14 週：GEE 進階 — Landsat 長期趨勢分析與韌性監測

## 檔案

| 路徑 | 說明 |
|---|---|
| `course_materials/Pre-lab-Week14.md` | 第 14 週課前閱讀與檢查表 |
| `course_materials/Week14-Student.ipynb` | 課程 Drive 下載的學生版練習 notebook |
| `notebooks/Week14_ARIA_v95_張育憲_Completed.ipynb` | 已補完所有程式空格與文字回答的完成版 notebook |
| `notebooks/Week14_ARIA_v95_張育憲_Completed_executed.ipynb` | 已完整執行並保留輸出的繳交版 notebook |
| `reports/Week14_ARIA_v95_張育憲_Completed_executed.html` | 已執行 notebook 匯出的 HTML 預覽 |
| `outputs/lab1_taroko_annual_ndvi_2000_2026.png` | Lab 1：太魯閣 2000–2026 annual NDVI 時序圖 |
| `outputs/lab1_taroko_ndvi_trend_map_2000_2026.png` | Lab 1 延伸：逐像素 NDVI 趨勢圖 |
| `outputs/lab2_taoyuan_pond_mndwi_map.html` | Lab 2：桃園埤塘 MNDWI 水體頻率與變化互動地圖 |
| `outputs/lab2_taoyuan_pond_change_stats.csv` | Lab 2：桃園埤塘水體面積變化統計 |
| `outputs/lab3_taroko_resilience_map.html` | Lab 3：太魯閣植被 recovery ratio 互動地圖 |
| `outputs/lab3_taroko_resilience_stats.csv` | Lab 3：植被恢復比例統計 |
| `scripts/check_gee_week14.py` | 本機 GEE 連線檢查腳本 |

## 完成內容

- S1：初始化 GEE 環境，使用 project `white-gate-489512-r8`。
- S2：完成 Landsat 5/7 與 Landsat 8/9 波段統一，並保留 `QA_PIXEL` 做雲與雲影遮罩。
- S3：完成 NDVI 與 MNDWI 指標計算。
- S4：建立 2000–2026 annual median NDVI 時序，加入線性趨勢、2009 莫拉克颱風與 2024 花蓮地震標記。
- S5：使用 `ee.Reducer.linearFit()` 建立太魯閣逐像素 NDVI 趨勢圖。
- S6：以 MNDWI 比較桃園埤塘 early period（2000–2005）與 recent period（2021–2026）的水體變化。
- S7：計算 2024 地震後植被 recovery ratio，評估受損區域恢復程度。
- S8b：完成 Landsat 與 Sentinel-2 跨感測器 NDVI / Delta-NDVI 比較。
- S8：完成期末反思題。

## 驗證

已使用 `jupyter nbconvert --execute` 執行完成版 notebook。

檢查結果：

- 已執行 notebook 無 code-cell errors。
- 完成版 notebook 無剩餘 `____` 或 `your-project-id` placeholder。
- Landsat 影像數：`878`
- Sentinel-2 影像數：`247`
- 26 年 NDVI 趨勢：`+0.00187 NDVI/year`

主要輸出結果：

| 項目 | 結果 |
|---|---|
| Lab 1 NDVI 趨勢 | `+0.00187 NDVI/year` |
| Lab 2 early water | `34.22 km²` |
| Lab 2 recent water | `31.20 km²` |
| Lab 2 net water change | `-3.02 km²` |
| Lab 3 impacted area | `76.83 km²` |
| Lab 3 mean recovery ratio | `0.287` |
| Lab 3 strong recovery | `17.2%` |
| Lab 3 non-recovery | `68.1%` |

## 備註

- Lab 2 的桃園埤塘統計使用近似桃園台地陸域 polygon，以避免把海面誤算為水體。
- 2026 年資料尚非完整年度，時序與恢復率解讀需視為 provisional。
- 本作業未使用外部 LLM API 或圖像生成 API。
