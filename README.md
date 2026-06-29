# MINFLUX Nanoscale Analysis Notebooks

This repository contains Jupyter notebooks used for analysing MINFLUX localization microscopy data, with a focus on nearest-neighbour analysis, ROI-based point-pattern analysis, membrane-partitioned comparisons, localization precision, intensity distributions, and nanobody / dimensionality comparisons.

The notebooks were developed for exploratory and publication-style analysis of nanoscale localization datasets. They are intended to be run interactively, because several steps use file pickers and manual ROI selection.

## Repository contents

| Notebook | Purpose |
|---|---|
| `MINFLUX 3D NNA.ipynb` | Loads 3D MINFLUX localization CSV files, selects ROIs, calculates nearest-neighbour distances, performs modelling, and generates publication-style NND plots and summary tables. |
| `MINFLUX Membrane Partitioned NNA Cluster Analysis.ipynb` | Loads membrane-separated MINFLUX datasets, splits apical and basal membranes, performs ROI-based NND analysis, clustering/modelling, and generates apical/basal comparison figures. |
| `2D vs 3D Analysis.ipynb` | Compares 2D and 3D MINFLUX datasets acquired with the same nanobody strategy, including ROI selection and NND-style summaries. |
| `X2 vs Q Analysis.ipynb` | Compares Q and X2 nanobody datasets, including manual circular ROI selection and publication-style comparison plots. |
| `Localization Precision Plotter.ipynb` | Loads MINFLUX localization precision CSVs and plots pooled precision distributions for sigma values. |
| `Intensities Plotter.ipynb` | Loads intensity CSV files and generates publication-style Na,K-ATPase α1 / β1 intensity comparison plots and summary CSVs. |
| `Points per ROI Plotter.ipynb` | Loads ROI summary CSVs and compares the number of localizations per ROI between conditions. |

## Expected input data

The notebooks are designed for processed MINFLUX-style CSV files. The exact required columns depend on the notebook, but commonly include:

- `tid`
- `mx`, `my`, `mz`
- `sx`, `sy`, `sz`
- membrane classification columns such as `classification`, `upper`, `lower`, `apical`, or `basal`
- ROI summary columns such as `n_localizations`
- intensity columns such as `Dim`, `Bright`, and `MINFLUX` / `MFX`

Raw microscopy files and large intermediate outputs are not included in this repository. If needed, provide example input files separately in a small `data/example/` folder.

## Installation

Create and activate a Python environment, then install the dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On Windows, activate the environment with:

```bash
.venv\Scripts\activate
```

## Running the notebooks

Launch JupyterLab or Jupyter Notebook from the repository folder:

```bash
jupyter lab
```

or:

```bash
jupyter notebook
```

Then open the relevant notebook and run the cells in order.

Several notebooks use interactive file dialogs and/or ROI selection windows. For those cells, use a local Python/Jupyter session rather than a headless server, because GUI windows are required.

## Outputs

Depending on the notebook, outputs may include:

- publication-style PNG and PDF figures
- ROI preview plots
- nearest-neighbour distance summaries
- model result CSV files
- top-model summary tables
- localization precision summaries
- intensity and ROI-count summary CSVs

By default, many notebooks save outputs to the Desktop or to analysis-specific output folders. Check the printed output paths after running each notebook.

## Recommended repository structure

A suggested structure for this repository is:

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   ├── MINFLUX 3D NNA.ipynb
│   ├── MINFLUX Membrane Partitioned NNA Cluster Analysis.ipynb
│   ├── 2D vs 3D Analysis.ipynb
│   ├── X2 vs Q Analysis.ipynb
│   ├── Localization Precision Plotter.ipynb
│   ├── Intensities Plotter.ipynb
│   └── Points per ROI Plotter.ipynb
├── data/
│   └── example/
├── figures/
└── results/
```

The `data/raw/`, `results/`, and generated figure folders are ignored by default to avoid accidentally committing large microscopy files or generated outputs.

## Reproducibility notes

Before committing notebooks to GitHub, clear notebook outputs:

```bash
jupyter nbconvert --clear-output --inplace "*.ipynb"
```

For notebooks stored in subfolders:

```bash
find . -name "*.ipynb" -exec jupyter nbconvert --clear-output --inplace {} \;
```

Optional but recommended: install `nbstripout` to automatically strip notebook outputs before commits.

```bash
pip install nbstripout
nbstripout --install
```

## Data availability

Large raw microscopy datasets are not stored in this repository. Add a short note here describing where the data can be accessed, for example:

```text
Processed example data are provided in data/example/. Full raw datasets are available from the corresponding author upon reasonable request / from [repository or DOI].
```

## Citation

If this repository accompanies a paper or preprint, cite it as:

```text
[Author names]. [Paper title]. [Journal/preprint server], [year]. DOI: [insert DOI]
```

## Contact

For questions about the analysis notebooks, contact:

```text
Bruno Stojcic
[affiliation]
[email or GitHub profile]
```
