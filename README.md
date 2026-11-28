# Drug Usage Data Analysis

## Project Overview

This STAT112 group project documents data cleaning and exploratory visualization for a tabular dataset on drug use and a recorded risk index.

## Objectives

- Prepare a consistent dataset for exploratory analysis.
- Examine how the recorded risk index varies across selected demographic, behavioral, and program participation categories.

## Dataset

The preprocessing notebook reads `usa_drugs_risk_dataset_dirty.csv`. Its saved outputs show 1,020 rows and 16 columns before duplicate removal and 1,011 rows after removal. Variables include demographic characteristics, stress and mental health scores, drug use frequency, family history, exercise days, drug awareness program participation, and the risk index.

## Methodology

The preprocessing notebook standardizes column names and category labels, removes duplicates, converts data types, and fills missing values using the mode, median, or mean as specified for each field. It also sets drug use frequency to zero and drug type to `None` for rows where the risk index is zero. The cleaned table is exported as `final data set4.csv`, which the visualization notebook reads.

## Visualizations

The visualization notebook preserves four embedded plots. The code comments credit the following contributions.

- **Furkan Şengül** created the scatter plot of stress score and risk index, with exercise days encoded by color and point size.
- **Arda Aslan** created the comparative box plot of risk index by family history and drug type. The plot hides outlier markers.
- **Burak Ali Koçer** created the split violin plot of risk index by drug type and gender.
- **Meriç Aycan** created the faceted count plot of risk-index intervals by drug awareness program participation.

## Technologies Used

- Python and pandas for data preparation.
- seaborn and Matplotlib for visualization.
- Jupyter notebooks saved in Google Colab.

## Repository Structure

```text
README.md
notebooks/
  Python_Data_Preprocessing.ipynb
  Python_Visualizations_Seaborn.ipynb
```

## Reproducibility and Limitations

The source and cleaned CSV files are absent from this repository. A complete rerun requires the original CSV and the intermediate export under the exact filenames used in the code. The saved tables and plots can be reviewed in the notebooks. The visualizations are descriptive and provide no basis for causal claims about the risk index or program participation.
