# High-pressure CO₂ rheology — research notebooks

Historical experiments combining conventional rheological fitting with early physics-informed modeling. This repository preserves the exploratory notebooks and saved outputs that preceded the more structured [CO2MachineLearning project](https://github.com/khperera/CO2MachineLearning).

<img src="docs/images/archived-fit.png" width="760" alt="Historical viscosity-versus-angular-frequency plot with a fitted curve and multiple experimental conditions">

*Saved output from the first code cell of Co2.ipynb: complex-viscosity observations across experimental conditions and a fitted curve. The plot is extracted unchanged from the notebook, not newly regenerated.*

## What to read

| Notebook | Contents |
|---|---|
| [Co2.ipynb](Co2.ipynb) | Solubility/rheology exploration, Cross/WLF-style fitting and response plots. |
| [DeepXDECoding.ipynb](DeepXDECoding.ipynb) | Early DeepXDE examples, rheometer-flow experiments, visualizations and an auxiliary Lorenz inverse-problem example. |

These notebooks mix standalone examples and evolving experimental models. Saved output is useful for following the research, but a single Run All command is not a supported reproduction path.

## Relationship to the main project

Use [CO2MachineLearning](https://github.com/khperera/CO2MachineLearning) as the entry point for the later inverse-model implementation, its included time-series data and data-preview command. This repository retains earlier scientific context rather than duplicating that entry point.

## Running the notebooks

See [the reproduction guide](docs/REPRODUCIBILITY.md). The notebooks contain local data paths, version-specific TensorFlow/DeepXDE calls and cells that depend on earlier interactive state. Much of the source experimental data is not bundled here.

You can inspect the notebooks and their figures on GitHub without installing the research stack.

## Files retained for context

Lorenz.npz supports the auxiliary Lorenz example; it is not polymer experiment data. Checkpoint files and loss/train/test DAT files are saved numerical artifacts whose generating settings need to be reconstructed from the corresponding notebook.

## Scientific scope

The notebooks document exploration, not a packaged validated predictor. Reusing a fitted rheological relationship requires the original experiment's units, conditioning, calibration and data provenance. The documentation changes preserve the scientific contents and do not claim a newly reproduced result.

No project-wide redistribution license is currently declared.
