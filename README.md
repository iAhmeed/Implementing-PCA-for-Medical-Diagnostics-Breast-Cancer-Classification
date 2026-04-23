# Breast Cancer PCA Analysis

## Project Overview

This project performs Principal Component Analysis (PCA) on a breast cancer dataset to reduce dimensionality and visualize the key principal components for classification. It standardizes the original features, computes the covariance matrix, extracts eigenvalues and eigenvectors, and produces a reduced dataset containing the first two principal components.

The notebook also generates a scree plot and a scatter plot of the first PCA plane to help interpret the feature variance and class separation.

## Content Description

- `main.ipynb` - The primary Jupyter Notebook with the complete PCA workflow:
  - data loading and inspection
  - feature standardization
  - correlation matrix visualization
  - covariance matrix calculation
  - eigen decomposition
  - variance explained analysis
  - 2D PCA visualization
  - export of the reduced dataset
- `data.csv` - The original breast cancer dataset used for analysis.
- `reduced_breast_cancer_data.csv` - The exported reduced dataset containing the first two principal components and diagnosis labels.
- `plots_outputs/` - Folder for any saved visual outputs or exported plots (if populated).

## Project Structure

```
├── data.csv
├── main.ipynb
├── reduced_breast_cancer_data.csv
├── plots_outputs/
├── requirements.txt
└── README.md
```

## Prerequisites

- Python 3.8 or later
- pip package manager
- Jupyter Notebook or JupyterLab

## Setup Instructions

1. Open the project folder in your code editor or terminal.
2. Create and activate a Python virtual environment.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

3. Install required Python packages.

```powershell
pip install -r requirements.txt
```

4. Launch Jupyter Notebook.

```powershell
jupyter notebook
```

5. Open `main.ipynb` and run the notebook cells sequentially.

## Usage

- The notebook reads `data.csv` and performs PCA on the feature data.
- After execution, it saves the processed output to `reduced_breast_cancer_data.csv`.
- Visualizations are displayed inline in the notebook, including a correlation heatmap, scree plot, and PCA scatter plot.

## Notes

- Ensure `data.csv` is available in the project root before running the notebook.
- If you want to save figures to `plots_outputs/`, update the notebook code to export the plots explicitly.
- The reduced data file can be used for further analysis, classification models, or reporting.
