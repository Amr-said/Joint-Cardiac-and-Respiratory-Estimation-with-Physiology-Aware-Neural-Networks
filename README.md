# Lightweight Physiological Signal Recovery from PPG

Amr Sabaa | King Fahd University of Petroleum and Minerals (KFUPM)

This project investigates joint cardiac and respiratory information recovery from photoplethysmography (PPG), using V6, V6-ECG, PCDT, and PMST architectures. The final experimental scope is the BIDMC PPG and Respiration Dataset.

## Notebooks

- **PPG - Draft**: the original research and development notebook, including intermediate experiments, debugging steps, and saved outputs. It is retained as a historical record and is not intended to be executed from start to finish. It may contain exploratory work outside the final BIDMC scope.
- **`PPG_BIDMC_Final.ipynb`**: the organized final submission, focused on BIDMC. It includes model definitions, preprocessing, training objectives, evaluation code, ablation experiments, and historical results. Use this notebook as the main entry point.

## Setup and execution

Download or clone the repository, then open a terminal in the directory containing this README, `requirements.txt`, and `models/`.

```bash
python -m pip install -r requirements.txt
python smoke_test.py
jupyter notebook PPG_BIDMC_Final.ipynb
```

Open the notebook from the repository root. The default Run All executes synthetic model checks and displays archived summary tables without training. The companion source files must remain alongside the notebook.

## Dataset and optional training

Download BIDMC version 1.0.0 from [PhysioNet](https://physionet.org/content/bidmc/1.0.0/) and place its CSV files in `data/BIDMC/bidmc_csv/`. The original patient partition is provided in `configs/PATIENT_SPLIT.csv`. The reserved internal test is not used in the training workflow.

Set `RUN_TRAINING = True` to train V6 and PCDT, then `RUN_EVALUATION = True` to evaluate their checkpoints. PMST training (`RUN_PMST = True`) requires the rate-training caches. Keep these flags disabled for the default demonstration. A GPU is recommended for full training.

## Repository contents

| Path | Description |
| --- | --- |
| `models/` | Model architectures and objectives |
| `configs/` | Original patient partition |
| `core.py`, `train_rate.py`, `evaluate_rate.py`, `train_pmst.py` | Local workflow code used by the notebook |
| `historical_scripts/` | Original research scripts |
| `baselines/upstream.json` | External baseline repositories and recorded commits |
| `results/` | Archived experimental summary tables |
| `smoke_test.py` | Synthetic model verification |
| `requirements.txt` | Dependencies for the main notebook |

## Reproduction notes

The default execution and synthetic model checks passed in the previous verification run; logs are included. Full training on BIDMC, complete external baseline execution, and exact reproduction of historical results have not been verified end to end. The portable training workflow regenerates targets instead of relying on historical caches. Historical baseline and matched experiment cells are source listings, not standalone executable stages. Historical scripts retain original paths. No raw patient signals or trained weights are bundled. External baseline code is not redistributed; consult the upstream repositories and their licenses.
