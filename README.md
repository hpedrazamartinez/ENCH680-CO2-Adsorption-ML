# ENCH680-CO2-Adsorption-ML
ENCH 680 course project: reproducing Yuan et al. (2021) with Python

## Reproduce the analysis

1. Install the recorded package versions:
   ```bash
   pip install -r requirements.txt
   ```
2. Open `ENCH680_CO2_Adsorption_Reproduction_Henry_and_Kyra.ipynb` in Jupyter or Google Colab.
3. Run the notebook from the repository root. It uses the tracked `data.xlsx`; in Colab, it falls back to a source-controlled commit.

The notebook is intended to be deterministic for an explicit seed (`SEED = 42`) and fixed package versions. The reproducibility audit and audit tool are documented in [REPRODUCIBILITY_AUDIT.md](REPRODUCIBILITY_AUDIT.md).
