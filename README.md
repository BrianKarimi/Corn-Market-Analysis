# Corn Market Analysis

## Overview

This repository contains a Jupyter Notebook that analyzes key aspects of the corn market, with a particular focus on **domestic utilization**, **feed residuals**, **exports**, and **seasonality patterns**. The analysis uses data visualization and exploratory techniques to understand trends, composition, and variability over time.

The notebook is intended for **academic research, policy analysis, and applied data analysis**, and is suitable for coursework, thesis work, or analytical portfolios.

---

## Contents

* `corn.ipynb`
  Main analysis notebook. Includes:

  * Data preparation and cleaning
  * Export intensity analysis (% of total supply)
  * Domestic utilization composition (industrial use, feed & residual, seed use)
  * Trend, composition, and seasonality visualizations
  * Simulated boxplots and alternative views of variability

* `.gitignore`
  Excludes Jupyter checkpoints and system files from version control.

---

## Data

The notebook assumes a structured dataset with variables such as:

* `marketing_year`
* `total_supply`
* `exports`
* `industrial_use`
* `feed_residual`
* `seed_use`

> **Note:** The data source is not included in this repository. Users should ensure data is loaded in the notebook before execution.

---

## Methods

The analysis relies on:

* **Python**
* **Pandas** and **NumPy** for data manipulation
* **Plotly Express** for interactive visualization

Key analytical approaches include:

* Export intensity ratios
* Stacked and area-based composition analysis
* Time-series trend visualization
* Simulated seasonality analysis using boxplots and distribution-based methods

---

## How to Run the Notebook

1. Clone the repository:

   ```bash
   git clone https://github.com/USERNAME/REPO_NAME.git
   ```

2. Navigate to the project directory:

   ```bash
   cd REPO_NAME
   ```

3. Open the notebook:

   ```bash
   jupyter notebook corn.ipynb
   ```

   or open it directly in **VS Code**.

---

## Version Control

This project uses **Git versioning**. Each commit represents a meaningful stage of the analysis, making it easy to track changes, reproduce results, and revert to earlier versions if needed.

---

## Intended Use

* Academic research and thesis work
* Policy and market analysis
* Learning and demonstration of time-series visualization techniques

---

## License

This project is provided for educational and research purposes. Add a license file if you intend to distribute or reuse the code publicly.

---

## Author

Created by **[Your Name]**
Feel free to adapt or extend the analysis for your own research needs.
