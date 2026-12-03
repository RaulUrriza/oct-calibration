# OCT Calibration

Short description (1–2 sentences): what this project does and why.
Example: *Tools to read LabVIEW acquisition files from the SS-OCT setup and compute the system calibration (k-linearization, dispersion compensation, axial scale).*

## Overview

- What problem it solves
- Which setup / instrument it relates to
- Current status (e.g. *work in progress*, *used in paper X*)

## Repository structure

```
├── data/          # raw and processed data (not tracked by Git)
├── notebooks/     # exploratory analysis
├── src/           # reusable code (readers, processing functions)
├── results/       # figures and outputs
├── environment.yml
└── README.md
```

## Installation

```bash
git clone https://github.com/<user>/oct-calibration.git
cd oct-calibration
conda env create -f environment.yml
conda activate oct-calibration
```

## Data

- Where the data comes from (setup, LabVIEW version, acquisition VI)
- File formats (`.tdms`, `.lvm`, `.bin`) and how they are organised
- Where to get it (data is not included in this repository)

## Usage

```python
from src.readers import read_tdms

data = read_tdms("data/raw/measurement.tdms")
```

Main notebooks:
- `notebooks/01_explore_data.ipynb` – first look at the raw data
- `notebooks/02_calibration.ipynb` – calibration procedure

## Results

Brief summary of the main outputs, or link to figures in `results/`.

## Citation

If you use this code, please cite:

> Urriza-Arpal, R. et al. *Title*. Journal (Year). DOI

## Author

Raul Urriza-Arpal – Nicolaus Copernicus University, Toruń
raul.urriza@umk.pl

## License

This project is licensed under the MIT License – see [LICENSE](LICENSE).