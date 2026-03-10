# Quantifying the Impact of Sampling Error in Composite Index Construction

This repository accompanies the article below and contains the code used for the analysis.  
If you use this repository or build upon this work, please cite the publication.

---

> [!NOTE]
> **Citation**  
> Feldmeyer, D., Folch, D.C. & Tate, E. (2026)  
> Quantifying the Impact of Sampling Error in Composite Index Construction.  
> *Social Indicators Research*, 182, 15.  
> https://doi.org/10.1007/s11205-026-03827-7

---

## Overview of the Analysis

### 1. Data Preparation

- Download American Community Survey (ACS) **Variance Replicate Tables (VRTs)** from  
  https://www.census.gov/programs-surveys/acs/data/variance-tables.html
- Construct composite variables (e.g., elderly population) using multiple ACS indicators
- Calculate **Margins of Error (MOE)** for these composite variables

---

### 2. Vulnerability Index Construction

- Build **81 versions** of a social vulnerability index
- Quantify and visualize the MOE for each index replicate
- Analyze how MOE varies across the vulnerability spectrum

---

### 3. Global Sensitivity Analysis

- Define parameter space (normalization, aggregation, MOE bounds, weights)
- Compute **Sobol indices** to assess sensitivity of results to each modeling choice
- Visualize rank variation and interaction effects

---

## Data Sources

> [!NOTE]
> Input data are not included in this repository because they are openly available from official sources and can be accessed directly.

- **ACS Variance Replicate Tables (VRTs)**  
  https://www.census.gov/programs-surveys/acs/data/variance-tables.html

---

## License

This repository is released under the MIT License.
The associated publication is licensed under CC-BY 4.0.