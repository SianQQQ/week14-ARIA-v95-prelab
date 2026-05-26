# Week 14 Pre-Lab — ARIA v9.5

NTU Remote Sensing & Spatial Information Analysis  
Week 14: GEE Advanced — Landsat Multi-Decadal Trend Analysis & Resilience

## Files

| Path | Description |
|---|---|
| `course_materials/Pre-lab-Week14.md` | Week 14 pre-lab notes and checklist |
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

## Git Status

This repository is local only unless a remote is added later.
