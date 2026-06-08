# Employee Dataset Cleaning

A data cleaning project on a synthetic employee dataset using Pandas, 
following a structured 5-step workflow: Load, Inspect, Clean, Review, Export.

## Issues Found & Fixed

- **211 missing values** in `Age` → filled with column mean
- **24 missing values** in `Salary` → filled with column mean
- **`Join_Date`** stored as string → converted to datetime using `pd.to_datetime()`
- **Negative phone numbers** → converted to positive with `abs()`, then invalid numbers 
  (not exactly 10 digits) replaced with `NaN` using `np.nan`
- **`Department_Region`** contained two pieces of information → split into 
  `Department` and `Region` columns

## Technologies
- Python
- Pandas
- NumPy
- Jupyter Notebook

## Dataset
Synthetic employee dataset: 1020 rows × 12 columns (raw) → 1020 rows × 13 columns (cleaned)

## Project Source
This project is part of the [roadmap.sh Data Analyst path](https://roadmap.sh/projects/clean-csv).

## How to Run
1. Clone the repository
2. Install dependencies: `pip install pandas numpy jupyter`
3. Open the notebook: `jupyter notebook clean_employee_dataset.ipynb`
4. Run all cells from top to bottom
