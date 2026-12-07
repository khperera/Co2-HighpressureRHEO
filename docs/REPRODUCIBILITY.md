# Notebook reproduction guide

## Orientation

Co2.ipynb contains multiple evolving definitions and fitting attempts. DeepXDECoding.ipynb combines a heat-equation example, rheometer-flow experiments, plotting and an auxiliary Lorenz inverse problem. Treat these as separate experiments and use a fresh kernel for the cells you intend to reproduce.

## Dependencies and inputs

Imports include NumPy, pandas, SciPy, Matplotlib, seaborn, TensorFlow, DeepXDE and Plotly. Excel inputs need an XLSX reader. Jupyter is required for execution. The original environment was not locked.

Some cells use TensorFlow v1 compatibility mode, eager/graph settings, older DeepXDE APIs or notebook extension installation commands. Do not assume one modern backend configuration will run every cell unchanged.

Local drive paths point to spreadsheets, experimental data and a reaction NPZ file that are not bundled. Identify and supply those inputs before rerunning the affected cells. Lorenz.npz is included for the auxiliary Lorenz example.

## Preserved artifacts

Model checkpoints and loss/train/test DAT files remain in place. Their presence is not enough to reconstruct the original run: match the notebook cell, backend, network, parameters and data before loading them.

docs/images/archived-fit.png is the first PNG output of the first code cell in Co2.ipynb, extracted without altering its pixels. It is a historical fit illustration, not a newly run benchmark.

## Later implementation

For a clearer starting point, follow the data preview and implementation guide in https://github.com/khperera/CO2MachineLearning.
