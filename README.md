# Week 14 — ARIA v9.5 Resilience Monitor

NTU Remote Sensing & Spatial Information Analysis  
Week 14: GEE Advanced — Landsat Multi-Decadal Trend Analysis & Resilience

## Files

| Path | Description |
|---|---|
| `course_materials/Pre-lab-Week14.md` | Week 14 pre-lab notes and checklist |
| `course_materials/Week14-Student.ipynb` | Original student exercise notebook downloaded from course Drive |
| `notebooks/Week14_ARIA_v95_張育憲_Completed.ipynb` | Completed notebook with all exercise blanks and reflections filled |
| `notebooks/Week14_ARIA_v95_張育憲_Completed_executed.ipynb` | Executed notebook with outputs retained |
| `reports/Week14_ARIA_v95_張育憲_Completed_executed.html` | HTML preview exported from the executed notebook |
| `outputs/lab1_taroko_annual_ndvi_2000_2026.png` | Lab 1 annual NDVI time-series figure |
| `outputs/lab1_taroko_ndvi_trend_map_2000_2026.png` | Lab 1 pixel-level NDVI trend map |
| `outputs/lab2_taoyuan_pond_mndwi_map.html` | Lab 2 interactive Taoyuan MNDWI water-frequency and pond-change map |
| `outputs/lab2_taoyuan_pond_change_stats.csv` | Lab 2 pond water area change statistics |
| `outputs/lab3_taroko_resilience_map.html` | Lab 3 interactive vegetation recovery-ratio map |
| `outputs/lab3_taroko_resilience_stats.csv` | Lab 3 recovery statistics |
| `scripts/check_gee_week14.py` | Local GEE connection check for the W14 environment |

## Environment Status

- GEE project: `white-gate-489512-r8`
- Python packages checked by script: `earthengine-api`, `geemap`
- Quick test: samples SRTM elevation at `[121.5, 24.1]`

Run:

```bash
python3 scripts/check_gee_week14.py
```

Expected result:

```text
GEE connected — elevation: <number> m
Week 14 pre-lab environment ready.
```

## Week 14 Focus

- Upgrade from W13 Sentinel-2 short time series to W14 Landsat 20+ year trend analysis.
- Harmonize Landsat 5/7 and Landsat 8/9 spectral band names before computing indices.
- Use Landsat QA_PIXEL for cloud and shadow masking.
- Interpret NDVI linear trends as greening, browning, or stable vegetation.
- Use MNDWI time series for long-term water body and Taoyuan pond disappearance analysis.
- Connect disturbance recovery to resilience metrics such as recovery rate, recovery ratio, and time to recovery.

## Verification

- `jupyter nbconvert --execute` completed successfully for the final notebook.
- Executed notebook error scan found `0` code-cell errors.
- Main GEE counts from executed notebook:
  - Landsat images: `878`
  - Sentinel-2 images: `247`
  - 26-year NDVI trend: `+0.00187 NDVI/year`
