# Reproducibility Audit

Generated from the repository's current notebook and data files.

## Determinism checks

- **Fixed project seed:** PASS — `SEED = 42`.
- **NumPy global seed:** PASS — `np.random.seed(SEED)` is set after imports.
- **Seeded train/test split:** PASS — the split and imputation split use `random_state=SEED`.
- **Seeded 5-fold cross-validation:** PASS — `KFold` uses `shuffle=True` and `random_state=SEED`.
- **Core package versions:** PASS — `scikit-learn`, XGBoost, and LightGBM versions are recorded in `requirements.txt`.
- **Local input integrity:** PASS — `data.xlsx` is tracked in the repository.

## Input integrity

- `data.xlsx` SHA-256: `46E6369CE84A1D60A3409718599826BCDC838AE617A1A08314297C26EFC01669`
- Notebook SHA-256: `F5DA42ECFF36139EA9B2A99472C30544694DA3D715072CD98EA8C11DBB16B3FD`
- Pinned data fallback commit: `68b45d30574db51041bef7dfa9c9c37b52ea0d75`

## Audit findings

1. **Data source:** the notebook now prefers the tracked `data.xlsx`. Colab and other environments without the file download `data.xlsx` from the pinned repository commit instead of a mutable branch.
2. **Randomness:** `SEED = 42` controls train/test splits, cross-validation, random forests, boosting models, and permutation importance. NumPy now also uses the same seed.
3. **Environment:** `requirements.txt` pins the core model-library versions observed in the notebook: scikit-learn 1.6.1, XGBoost 3.4.1, and LightGBM 4.6.0.
4. **Parallelism:** boosted-model settings use `n_jobs=1` in the main comparison where available. Random-forest grid-search fitting still uses `n_jobs=-1`, so reruns on different CPU counts may show small numerical or ordering differences.
5. **Outputs:** the notebook writes figures under `figs/`, while summary tables are written as in-notebook result objects and `results_main_table.csv`.

## Remaining limitations

- The full environment is not locked: NumPy, pandas, plotting, and Excel dependencies are minimum constraints rather than exact pins.
- Hardware, BLAS implementations, and parallel implementation details can still produce minor floating-point differences.
- The notebook should be rerun with `requirements.txt`, and the complete package/version report should be refreshed by running `python audit_reproducibility.py`.
- Saved notebook outputs should be cleared before a clean rerun and refreshed only after a successful end-to-end execution.
