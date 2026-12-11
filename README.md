# hcde-410-final

# Analyzing Cardiovascular Disease Mortality Across Sex and Racial/Ethnic Groups

## Project Overview

This project analyzes differences in cardiovascular disease mortality across sex and racial and ethnic groups in the United States. Using publicly available CDC and National Center for Health Statistics (NCHS) datasets, I examine how heart disease mortality rates differ between male and female populations, how rates vary across racial and ethnic groups, and how these disparities have changed over time.

The project uses data visualization and descriptive statistical analysis to identify patterns in cardiovascular mortality and explore what these differences may suggest about inequalities in healthcare access, diagnosis, and treatment.

## Research Question

**How do age-adjusted heart disease mortality rates differ by sex within racial and ethnic groups in the United States, and how have these disparities changed over time?**

Supporting questions include:

- How do mortality rates differ between male and female populations?
- Which racial and ethnic groups experience higher mortality rates?
- Do sex-related differences vary across racial and ethnic groups?
- How have mortality rates and disparities changed over time?

## Repository Contents

| File | Description |
|---|---|
| `MainCode_Graphs.ipynb` | Jupyter Notebook containing data preparation, analysis, calculations, and visualizations. |
| `Project_Report.ipynb`  | Jupyter Notebook containing research findings, analysis, and overal report of project. |
| `README.md` | Project overview, dataset information, and instructions for reproducing the analysis. |
| `LICENSE` | License information for the project. |


## Data Sources

This project uses publicly available datasets from the CDC and NCHS.

1. **U.S. Chronic Disease Indicators (2019–2022):** Used for preliminary comparisons of leading causes of death and mortality rates.
   - Source: https://www.cdc.gov/cdi/

2. **Historical CDC Cardiovascular Disease Mortality Dataset (2000–2019):** Used to examine historical and county-level cardiovascular mortality patterns.
   - Source: [Insert the original dataset URL]

3. **NCHS Heart Disease Mortality Dataset (2018–2024):** Used for the primary analysis comparing age-adjusted heart disease mortality rates across sex and racial and ethnic groups.
   - Source: https://catalog.data.gov/dataset/dqs-death-rates-for-heart-disease-by-sex-race-hispanic-origin-and-age-united-states-from-c

## Methodology

The analysis was conducted using Python in Jupyter Notebook.

The main steps included:

1. Importing and exploring the datasets.
2. Cleaning and organizing demographic and mortality-rate information.
3. Filtering observations by sex, race, ethnicity, and year.
4. Comparing mortality rates between male and female populations.
5. Comparing mortality rates across racial and ethnic groups.
6. Examining differences between Black and White populations.
7. Calculating percentage changes in mortality rates from 2018 to 2024.
8. Creating visualizations to communicate trends and disparities.

The analysis uses descriptive comparisons and does not establish causal relationships or statistical significance.

## Key Findings

The analysis identified several patterns:

- Men had higher heart disease mortality rates than women across all racial and ethnic groups examined.
- Non-Hispanic Black individuals experienced the highest mortality rates among the groups analyzed.
- Asian individuals experienced the lowest reported mortality rates.
- Mortality rates generally decreased between 2018 and 2024, although the amount of change varied across demographic groups.
- Racial disparities persisted throughout the period, even when the differences between groups narrowed.

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- Matplotlib
- NumPy (if used in the notebook)

## How to Run the Project

1. Clone or download this repository.
2. Make sure Python and Jupyter Notebook are installed.
3. Install the required libraries:

   ```bash
   pip install pandas matplotlib numpy jupyter
   ```

4. Download the datasets from the sources listed above.
5. Place the dataset files in the locations expected by the notebook, or update the file paths in the notebook.
6. Open `MainCode_Graphs.ipynb` in Jupyter Notebook.
7. Run the notebook cells from beginning to end to reproduce the analysis and visualizations.

## Limitations

This project uses publicly available, aggregated mortality data. The datasets do not provide individual patient experiences, diagnostic histories, or detailed information about healthcare access and treatment.

The analysis is descriptive and does not establish why mortality differences occur. It also does not include confidence intervals or statistical significance testing. Demographic categories and age restrictions may limit how broadly the findings can be applied.

## Acknowledgments

This project was completed as part of HCDE 410 at the University of Washington. Data was obtained from publicly available CDC and NCHS resources.