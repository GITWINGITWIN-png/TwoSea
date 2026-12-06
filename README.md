# Thai sea level and climate indices: wavelet coherence

A replication of Song & Chen (2022) on Thai data. The original study used wavelet coherence (WTC) and multiple wavelet coherence (MWC) on 82 North American tide gauges. This project applies the same method to two Thai stations, one on each coast, against eight climate indices from 1951 to 2023.

- **Andaman Sea:** Ko Taphao Noi (PSMSL 446, UHSLC 148A)
- **Gulf of Thailand:** Ko Lak (PSMSL 174, UHSLC 328A)
- **Indices:** Niño3.4, SOI, PDO, TPI, AMO and NAO from the original study, plus DMI (Indian Ocean Dipole) and WNPMI (western North Pacific monsoon), because Thailand sits between the Indian and Pacific Oceans

This was a solo course project for Algorithmic-Oriented Digital Signal Processing at Kasetsart University, October 2026.

## Findings

1. **The two coasts respond differently.** Andaman sea level is significantly coherent with SOI, DMI, WNPMI and Niño3.4 at 2 to 7 year periods. The Gulf of Thailand shows no coherence above the noise level with any index. This held in all 8 sensitivity tests.
2. **The phase matches the physics.** For all four Andaman indices, the sign of the relationship matches the coastal Kelvin-wave mechanism predicted before the results were in. Which index matters most cannot be settled (see point 4).
3. **Combining indices with MWC adds nothing over a single index.** The original study reported that the share of significant coherence rises from 14% to 96% as more indices are combined. Pure noise produces the same rise unless the significance threshold is adjusted for the number of indices. With thresholds set by Monte Carlo simulation and a 1000-replication null control, the gain disappears.
4. **The data has a problem after 2005.** Monthly series built here by filtering and decimating hourly data agree with PSMSL to about 1 mm. However, the two archives of the Ko Taphao Noi gauge disagree by about 100 mm after 2005. This affects only the ranking of indices, not findings 1 to 3.

The full report is in Thai: [reports/final/report.pdf](reports/final/report.pdf).

## What is in the code

- `wtc/`: the continuous wavelet transform, WTC, MWC, smoothing, multirate filtering and Monte Carlo significance tests, written from first principles. `pycwt` is used only to check the results (`scripts/validate_wtc.py`), never to produce them.
- `scripts/`: the pipeline, from downloading data to the final figures.
- `tests/`: pytest tests for the transform, coherence, MWC, filtering and significance code.
- `notebooks/`: step-by-step notebooks that reproduce each section of the report.

## Run it

Requires [uv](https://docs.astral.sh/uv/) and Python 3.12 or newer.

```bash
uv sync

# Data
uv run python scripts/fetch_data.py
uv run python scripts/check_data.py
uv run python scripts/build_series.py

# Analysis
uv run python scripts/verify_decimation.py
uv run python scripts/run_wtc.py
uv run python scripts/run_mwc_null.py
uv run python scripts/run_mwc.py
uv run python scripts/null_control.py --nrep 1000
uv run python scripts/sensitivity.py --all

# Figures and report
uv run python scripts/make_figures.py
uv run --group report python scripts/make_infographics.py
cd reports/final && latexmk -xelatex report.tex
```

Tests: `uv run --group dev pytest tests`

Notebooks: `uv run --group dev --group reference python scripts/run_notebooks.py`

## Reference

Song, C. and Chen, X. (2022). Multivariate analysis of multiscale periodicity in North American annual mean sea level based on wavelet coherence and multiple wavelet coherence. Journal of Water and Climate Change, 13(9), 3435–3457. [doi:10.2166/wcc.2022.180](https://doi.org/10.2166/wcc.2022.180)

---

รายงานฉบับเต็มเป็นภาษาไทย อยู่ที่ [reports/final/report.pdf](reports/final/report.pdf)
