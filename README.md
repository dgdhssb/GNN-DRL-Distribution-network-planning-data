# GNN-DRL distribution network planning data

Dataset for *Multi-Objective Planning of Distributed Energy Resources in Distribution Networks via Graph Neural Networks and Deep Reinforcement Learning*.

This release contains hourly input profiles and 40 scenario label files. Scenario files contain optimisation targets and associated solver diagnostics. Model comparison tables and training logs are excluded.

## Dataset inventory

| Directory | Files | Coverage |
| --- | ---: | --- |
| `data/raw/ieee33/` | 1 MAT | 8,760 hourly observations |
| `outputs/v20_q_full/` | 16 NPZ | Full-year Volt-VAR control |
| `outputs/v20/q_labels/` | 16 NPZ | Short-horizon Volt-VAR control |
| `outputs/v20/tf_labels/` | 4 NPZ | Coupled 65-bus feeder, 61 days |
| `outputs/v19/labels/` | 4 NPZ | Planning scenarios |

Use the relative path as the scenario identifier. File names repeat across directories. Keep the two Volt-VAR horizons separate.

## Reading the data

Download and extract the repository ZIP from **Code > Download ZIP**. Run the following example from the repository root with Python, NumPy and h5py installed.

```python
from pathlib import Path
import h5py
import numpy as np

with h5py.File("data/raw/ieee33/Data_IEEE33_ready.mat", "r") as f:
    for field in ("Pp", "Qp", "PVu"):
        print(field, f["Data"][field].shape)

paths = sorted(Path("outputs").rglob("*.npz"))
assert len(paths) == 40
with np.load(paths[0], allow_pickle=False) as labels:
    for key in labels.files:
        print(key, labels[key].shape, labels[key].dtype)
```

## Field guide

The MATLAB v7.3 file stores active demand (`Data/Pp`, W) and reactive demand (`Data/Qp`, var) for 33 buses. Photovoltaic capacity factors (`Data/PVu`, per unit) cover 32 non-slack buses. MATLAB and HDF5 readers may display the axes in opposite orders. Identify the time axis by its length of 8,760.

NPZ fields vary by scenario. Arrays retain their original order and scale.

| Field | Meaning |
| --- | --- |
| `q` | Reactive power setpoints |
| `x` | Allocation vector |
| `J` | Scenario objective value |
| `nfe` | Number of function evaluations |
| `minV` | Minimum voltage |
| `vviol` | Voltage violation metric |
| `J_worst` | Worst-case objective |
| `per_state` | State-specific values |
| `pv_ub`, `ess_ub` | Upper bounds for photovoltaic generation and energy storage |

[manifest.csv](manifest.csv) lists the relative path, byte size and SHA-256 digest of all 41 data files.

## Source and attribution

The hourly MAT file is redistributed unchanged under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Marcos Tostado-Véliz (2026). *Modified IEEE 33-Bus Distribution Network Dataset with Hourly Energy Community Demand and Distributed Energy Resources*. Zenodo. [10.5281/zenodo.22955492](https://doi.org/10.5281/zenodo.22955492).

The source DOI and licence apply only to the MAT file. The 40 NPZ files were generated for this study.
