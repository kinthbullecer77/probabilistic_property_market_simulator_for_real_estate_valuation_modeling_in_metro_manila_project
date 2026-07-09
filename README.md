# Probabilistic Property Market Simulator for Metro Manila: A Hedonic Regression Framework for Synthetic Real Estate Valuation Modeling

A synthetic real estate dataset generator for Metro Manila (NCR), built using a hedonic regression framework with probabilistic omitted variable design. This project produces five relational tables simulating property listings, comparable sales, formal appraisals, and neighborhood characteristics — calibrated to real Metro Manila market benchmarks — as a non-confidential training resource for Real Estate Analyst learners at Eskwelabs.

## Overview

*(This project generates a realistic synthetic property market dataset for Metro Manila covering residential condominiums, residential townhouses, and commercial office space across six districts (BGC, Makati CBD, Ortigas, Quezon City, Pasay, Mandaluyong). Three latent omitted variables — latent location desirability, seller motivation score, and property condition score — are deliberately injected into the data generating process and removed before export, creating realistic confounding that analysts must detect indirectly through hedonic regression residuals, sale-to-list ratio patterns, and appraisal-to-sale gaps.)*

## Project Structure

```
probabilistic_property_market_simulator/
│
├── data/
│   ├── synthetic_neighborhoods.csv
│   ├── synthetic_properties.csv
│   ├── synthetic_listings.csv
│   ├── synthetic_sales_comps.csv
│   └── synthetic_valuations.csv
│
├── README.md
├── .gitignore
├── Deliverable_1_Mathematical_Framework.ipynb
├── Deliverable_2_Python_Generator.ipynb
└── Deliverable_3_EDA.ipynb
```

## Tech Stack

**Programming Language**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

**Tools**

![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

**Python Libraries**

![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=plotly&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge)

## Dataset

The five generated CSV tables are too large to host directly on GitHub.

[![Download Data](https://img.shields.io/badge/_Download-Dataset-red?style=for-the-badge)](https://drive.google.com/drive/folders/1tdzrIAxTr0bCq30cMUoGdto6vnYQLor-?usp=sharing)
[![Access Report](https://img.shields.io/badge/_View-Report-blue?style=for-the-badge)](https://drive.google.com/file/d/1G8jmy3JG_qLLhXFSg-oncx8X_tpCsVdZ/view?usp=sharing)

After downloading, place all five CSV files inside the `data/` folder in the project root:

```
probabilistic_property_market_simulator/
└── data/
    ├── synthetic_neighborhoods.csv
    ├── synthetic_properties.csv
    ├── synthetic_listings.csv
    ├── synthetic_sales_comps.csv
    └── synthetic_valuations.csv
```

Alternatively, run **Deliverable 2** (`Deliverable_2_Python_Generator.ipynb`) to regenerate the dataset locally from scratch:

```python
# All five tables are generated and exported by running the notebook.
# Change the seed to produce a different-but-statistically-equivalent dataset.

SEED = 42   # change this to regenerate a new dataset
```

## Installation

Clone the repository and install the required dependencies:

```bash
git clone https://github.com/your-username/probabilistic_property_market_simulator.git
cd probabilistic_property_market_simulator
pip install -r requirements.txt
```

## Usage

```python
import pandas as pd

neighborhoods = pd.read_csv('data/synthetic_neighborhoods.csv')
properties    = pd.read_csv('data/synthetic_properties.csv')
listings      = pd.read_csv('data/synthetic_listings.csv')
sales_comps   = pd.read_csv('data/synthetic_sales_comps.csv')
valuations    = pd.read_csv('data/synthetic_valuations.csv')

print('neighborhoods :', neighborhoods.shape)
print('properties    :', properties.shape)
print('listings      :', listings.shape)
print('sales_comps   :', sales_comps.shape)
print('valuations    :', valuations.shape)
```
