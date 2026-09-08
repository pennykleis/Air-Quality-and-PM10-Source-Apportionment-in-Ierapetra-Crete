# Air Quality and PM10 Source Apportionment in Ierapetra, Crete

## Overview

This repository contains the data-processing, statistical-analysis, visualization, and source-apportionment workflow developed for an atmospheric air-quality study conducted in Ierapetra, Crete, Greece.

The study focuses on the temporal variability, chemical composition, and potential sources of atmospheric particulate matter (PM10), combining ground-based measurements, chemical speciation, meteorological observations, Positive Matrix Factorization (PMF), and satellite-derived aerosol information.

The repository is intended to document the analytical workflow and provide reproducible code for the main stages of the study.

## Study Objectives

The main objectives of the analysis were to:

* characterize PM10 concentrations and their temporal variability;
* compare measurements between monitoring locations;
* investigate the chemical composition of PM10;
* analyse organic carbon (OC), elemental carbon (EC), ions, metals, and polycyclic aromatic hydrocarbons (PAHs);
* investigate relationships between PM10 and meteorological conditions;
* identify major pollution sources using Positive Matrix Factorization;
* examine high-PM10 episodes, including Saharan dust events;
* investigate the relationship between ground-level PM10 and satellite-derived aerosol information.

## Measurement Campaign

The measurement campaign was conducted in Ierapetra, Crete.

Measurements included:

* 24-hour PM10 filter sampling;
* PM10 mass concentrations;
* organic and elemental carbon;
* water-soluble ions;
* major and trace elements;
* polycyclic aromatic hydrocarbons;
* meteorological parameters;
* supplementary air-quality sensor measurements.

Multiple monitoring locations were used to investigate spatial and temporal differences within the study area.

## Analysis Workflow

The general workflow of the project is:

1. Data preprocessing and quality control
2. PM10 temporal analysis
3. Chemical composition analysis
4. Site comparison
5. Meteorological analysis
6. PAH analysis
7. Positive Matrix Factorization
8. PMF diagnostics and factor interpretation
9. Saharan dust episode analysis
10. Satellite aerosol analysis
11. Visualization and interpretation of results

## Positive Matrix Factorization

Source apportionment was performed using EPA PMF 5.0.

The workflow included:

* preparation of concentration matrices;
* preparation of uncertainty matrices;
* evaluation of different factor solutions;
* analysis of base model runs;
* residual analysis;
* Bootstrap (BS);
* DISP;
* BS-DISP;
* interpretation of factor profiles using chemical tracers and relevant literature.

EPA PMF 5.0 itself is not included in this repository.

## Repository Structure

```text
.
├── README.md
├── requirements.txt
├── .gitignore
│
├── data/
│   └── README.md
│
├── src/
│   ├── data_processing/
│   ├── analysis/
│   ├── pmf/
│   └── remote_sensing/
│
├── notebooks/
│
├── results/
│   ├── figures/
│   └── tables/
│
└── docs/
```

## Data Availability

The raw and processed measurement datasets used in this study are not publicly distributed through this repository because they may be subject to data ownership, collaboration, or publication restrictions.

This repository therefore focuses primarily on the analytical methodology and source code.

Where appropriate, small example or synthetic datasets may be provided in the future to demonstrate the expected input structure and allow testing of the analysis workflow.

## Running the Analysis

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd YOUR-REPOSITORY
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

Install the required Python packages:

```bash
pip install -r requirements.txt
```

The analysis scripts assume that input datasets are stored locally in the appropriate `data/` directories.

## Main Tools

The project primarily uses:

* Python
* pandas
* NumPy
* SciPy
* Matplotlib
* Jupyter
* EPA PMF 5.0

Additional libraries may be listed in `requirements.txt`.

## Key Topics

`Air Quality` · `PM10` · `Atmospheric Aerosols` · `Source Apportionment` · `Positive Matrix Factorization` · `EPA PMF` · `PAHs` · `Meteorology` · `Saharan Dust` · `Remote Sensing` · `Environmental Data Analysis`

## Status

This repository is currently under development and is being reorganized from the original research workflow into a cleaner and more reproducible scientific project.

## License

No license is currently assigned to the repository.

Licensing terms may be added before public release. Any future software license will apply only to material for which the repository author has the appropriate rights and will not automatically apply to third-party or collaborator-owned datasets.

## Author

Panagiota Touloumi
