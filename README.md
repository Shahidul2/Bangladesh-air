# GS-DD: PM₂.₅ Forecasting in Bangladesh

This repository accompanies the manuscript *Physics-inspired neural network for PM₂.₅ forecasting with uncertainty quantification in Bangladesh*.

**GS-DD (Graph Surrogate Diffusion–Decay)** is a physics-inspired neural forecasting framework that combines a graph diffusion–decay surrogate, a learned source term, and soft physical-plausibility regularization. It is evaluated across 27 cities in Bangladesh at 1-, 6-, and 24-hour forecast horizons.

## Key features

- **Graph-based forecasting:** distance-weighted city graph with an implicit diffusion–decay update and learned graph-aware source.
- **Benchmarking:** Persistence, SeasonalNaive, VAR(6), HistGBR, LSTM, CityTransformer, Pointwise-DD, GCN-GRU, and GS-DD.
- **Physical plausibility:** retrospective PM₂.₅ > PM₁₀ and negative-prediction diagnostics, including violation frequencies and magnitudes.
- **Uncertainty quantification:** heteroscedastic residual-scale estimation, Monte Carlo dropout, isotonic calibration, and prediction intervals.
- **Probabilistic alerts:** validation-selected advisory and emergency thresholds for a 24-h-ahead hourly threshold-exceedance proxy at 65 μg m⁻³, not a regulatory 24-hour mean.

## Dataset

| Property | Value |
|---|---|
| Retained cities | 27 |
| Hourly records | 685,584 |
| Study period | January 2023 – November 2025 |
| Forecast horizons | 1, 6, and 24 hours |
| Neural-model seeds | 42, 123, 2026 |

Source: Tapon Paul (2026), [Bangladesh Air Quality Index (AQI) Dataset, Mendeley Data, version 2](https://doi.org/10.17632/9j447cynb9.2), CC BY 4.0. The archive contains the exact local 29-city input subset, from which the preprocessing notebook removes two redundant city series.

## Reproducibility

Download and extract [GS-DD_GitHub_Revision.zip](GS-DD_GitHub_Revision.zip). If the archive has already been extracted, open the `GS-DD-revision/` folder directly. Its README provides environment setup, dataset attribution, execution instructions, and reproducibility limitations.

Run the notebooks in this order:

| Notebook | Purpose |
|---|---|
| `00. Data Audit and Preprocessing.ipynb` | Dataset audit and cleaning |
| `00b. Experimental Protocol and Graph.ipynb` | Graph, features, scaling, and configuration |
| `01. Baselines.ipynb` | Conventional forecasting baselines |
| `02. Neural Baselines.ipynb` | Neural models and repeated-seed experiments |
| `03. Ablation Studies.ipynb` | Matched ablations and graph sensitivity |
| `04. Uncertainty Quantification.ipynb` | Calibration, interval evaluation, and alerts |
| `05. Final Figures and Analysis.ipynb` | Final statistics, tables, and figures |

The archive also contains `src/` (Python modules), `reference/` (recorded configurations and result tables), `requirements.txt`, and the compressed input dataset. Generated predictions, model checkpoints, and large intermediate outputs are excluded.

The data preparation and graph pipeline have been smoke-tested, and Persistence, SeasonalNaive, and VAR(6) reproduced their reference errors to numerical precision. A complete end-to-end reproduction in the original software environment has not yet been independently verified.

## Citation

Please cite the accompanying manuscript and its source dataset when using these materials.
