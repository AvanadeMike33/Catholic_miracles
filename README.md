# Historical Differences Between Catholic Saints and Blesseds

## Project Overview

This project was developed as part of Udacity's Data and Statistical Reasoning coursework.

The objective is to investigate historical patterns among Catholic saints and blesseds using descriptive statistics, data visualization, and statistical hypothesis testing.

The analysis focuses on whether religious status (Saint or Blessed) is associated with the historical century of death.

The project also examines data quality, missing values, historical date formats, and potential biases in historical records.

## Research Question

**Is religious status associated with the historical period of death among Catholic saints and blesseds?**

The following hypotheses were evaluated:

- **Null Hypothesis (H0):** Religious status and historical period of death are independent.
- **Alternative Hypothesis (H1):** Religious status and historical period of death are associated.

The significance level was set to 0.05.

## Dataset

The analysis uses `saints.csv`, containing 8,405 historical records and 9 original variables.

The dataset includes:

- `gcatholic_id`: Unique record identifier.
- `current_status`: Religious status (Saint or Blessed).
- `religious_order`: Religious order affiliation.
- `official_name`: Recorded name.
- `death_place`: Recorded place of death.
- `death_date_raw`: Original historical death date.
- `feast_date_raw`: Recorded feast date.
- `short_bio`: Short biographical description.
- `is_doctor_of_church`: Indicator of Doctor of the Church status.

### Dataset Provenance

The dataset was provided as a CSV file.

A possible upstream source is the `acutis-api` GitHub project:

https://github.com/italobotelho/acutis-api

However, the exact relationship between the CSV file and the upstream source, including its license and extraction methodology, has not yet been independently verified.

## Technologies

The project uses:

- Python
- Jupyter Notebook / JupyterLab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy

## Methodology

### 1. Exploratory Data Analysis

Initial exploration includes:

- Dataset dimensions and variable types.
- Descriptive statistics.
- Religious status distributions.
- Religious order frequencies.
- Missing-value assessment.
- Historical death-date exploration.

### 2. Data Cleaning

The cleaning process includes:

- Duplicate record verification.
- Missing-value assessment.
- Historical date-format classification.
- Extraction of available death years.
- Standardization of historical dates into centuries.
- Preparation of the analytical dataset.

The original historical date information is preserved.

Records are excluded from statistical comparisons only when the required variables are unavailable.

### 3. Data Visualization

Three visualizations were created:

1. Religious Status Distribution
2. Historical Distribution of Death Centuries
3. Religious Status by Historical Century

The third visualization directly addresses the research question by comparing religious status across historical periods.

### 4. Statistical Hypothesis Testing

A Pearson chi-square test of independence was used to investigate the association between:

- Religious status.
- Historical century of death.

Cramér's V was calculated to evaluate the strength of the association.

A sensitivity analysis was also conducted by excluding records associated with deaths in 1936.

## Results

The cleaned analytical dataset contains 8,135 observations.

### Original Analysis

- Observations: 8,135
- Chi-square statistic: 5367.7952
- Degrees of freedom: 20
- p-value: < 0.001
- Cramér's V: 0.8123

The null hypothesis was rejected.

The results indicate a strong statistical association between religious status and historical period of death within the analyzed dataset.

### Sensitivity Analysis

Records associated with deaths in 1936 were excluded to investigate the influence of this historical concentration.

Results:

- Observations: 6,108
- Chi-square statistic: 3414.5634
- Degrees of freedom: 20
- p-value: < 0.001
- Cramér's V: 0.7477

The association remained statistically significant after excluding 1936.

Although the effect size decreased, the relationship remained strong.

## Interpretation

The results suggest that Catholic saints and blesseds are distributed differently across historical centuries within the available dataset.

The large concentration of twentieth-century records, particularly those associated with deaths in 1936, contributes to the observed differences.

However, the association remains statistically significant when these records are excluded.

These findings describe statistical relationships rather than causal mechanisms.

## Limitations

Several limitations should be considered:

- The dataset is not a random sample of all historical Catholic saints and blesseds.
- Historical documentation and preservation practices may introduce selection bias.
- Some death dates are approximate or incomplete.
- Multiple records may represent individuals associated with the same historical events.
- The independence of individual observations cannot be fully established.
- Two expected-frequency cells were below five in each chi-square analysis.
- The dataset's original publication source and license require verification.

Consequently, the results should not be generalized beyond the analyzed historical records without further investigation.

## Repository Structure

The main project files are:

- `analysis.ipynb`: Complete exploratory and statistical analysis.
- `saints.csv`: Historical dataset used in the analysis.
- `requirements.txt`: Python dependencies.
- `README.md`: Project documentation.

## Installation and Usage

### 1. Clone the repository

git clone https://github.com/AvanadeMike33/Catholic_miracles.git

### 2. Navigate to the repository

cd Catholic_miracles

### 3. Install dependencies

python -m pip install -r requirements.txt

### 4. Launch JupyterLab

jupyter lab

Open `analysis.ipynb` and execute the cells sequentially.

Ensure that `saints.csv` is available in the same directory as the notebook.

## Conclusion

This project demonstrates how statistical methods can be applied to historical and biographical datasets.

The analysis identified a strong association between religious status and historical century of death among Catholic saints and blesseds.

The findings remained statistically significant after excluding the unusually large concentration of records associated with 1936.

The project also highlights the importance of data cleaning, transparent analytical decisions, and cautious interpretation when working with historical records.

## Author

Michele Giammarini


