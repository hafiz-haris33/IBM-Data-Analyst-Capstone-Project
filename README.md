# IBM Data Analyst Capstone Project

**Stack Overflow Developer Survey Analysis** | Hafiz Muhammad Haris Attique

An end-to-end data analytics capstone completed as part of the IBM Data Analyst Professional Certificate on Coursera. The project explores developer technology usage, future technology preferences, job postings, compensation, job satisfaction, and respondent demographics through Python notebooks, visualizations, dashboards, and a final presentation.

## Project overview

The objective is to turn survey and job-posting data into useful insights for developers, recruiters, and technology companies. The workflow covers data collection, cleaning, exploratory analysis, visualization, dashboard development, and communication of findings.

The initial survey exploration notebook records **65,457 rows, 114 columns, and 185 unique non-null country values** in the version containing duplicates. These are initial dataset statistics, not necessarily the sample sizes of subsequent analyses.

## Tools and technologies

- **Python and Jupyter Notebook:** data processing and reproducible analysis
- **Pandas and NumPy:** data manipulation, cleaning, and numerical analysis
- **Requests and Beautiful Soup:** API access and web scraping
- **SQLite and SQL:** querying survey data
- **Matplotlib and Seaborn:** exploratory and explanatory visualizations
- **OpenPyXL:** exporting job-posting counts to Excel
- **Business intelligence dashboards:** current usage, future preferences, and demographics
- **Microsoft PowerPoint and PDF:** final reporting

## Repository structure

| Module | Contents | Notebooks |
| --- | --- | ---: |
| [Module 1 - Data Collection](Module1_Data%20Collecion/) | HTTP requests, job data APIs, web scraping, dataset exploration | 5 |
| [Module 2 - Data Wrangling](Module2_Data%20Wrangling/) | Duplicate detection and removal, missing values, imputation, normalization | 6 |
| [Module 3 - Exploratory Data Analysis](Module3_Exploratory%20Data%20Analysis/) | Distributions, outliers, correlations, and exploratory analysis | 4 |
| [Module 4 - Data Visualization](Module4_Data%20Visualization/) | Histograms, box plots, scatter plots, bubble plots, pie charts, stacked charts, line charts, and bar charts | 9 |
| [Module 5 - Building a Dashboard](Module5_Building%20a%20Dashboard/) | Three dashboard screenshots and a PDF export | - |
| [Module 6 - Present Your Findings](Module6_FinalAssignment%20Present%20your%20Findings/) | Final presentation in PowerPoint and PDF formats | - |

## Analysis workflow

1. Collect job data from a course-provided JSON endpoint and scrape HTML tables containing programming-language information.
2. Explore the Stack Overflow survey dataset and inspect its dimensions, column types, and country coverage.
3. Investigate duplicates, missing values, and normalization techniques.
4. Examine compensation, age, work experience, employment, job satisfaction, and correlations using exploratory analysis.
5. Split semicolon-separated technology responses into individual entries to count technology mentions.
6. Create visualizations and dashboards for technology usage, desired technologies, and demographics.
7. Present findings, limitations, and industry implications in a final report.

## Dashboard previews

### Current Technology Usage

![Current technology usage dashboard](Module5_Building%20a%20Dashboard/Present_Technology.png)

### Future Technology Trends

![Future technology trends dashboard](Module5_Building%20a%20Dashboard/Future_Technology.png)

### Demographics

![Demographics dashboard](Module5_Building%20a%20Dashboard/Demographics.png)

[View the full dashboard PDF](Module5_Building%20a%20Dashboard/Stack_Overflow_Dashboard.pdf)

## Findings and implications

The final presentation discusses JavaScript and Python as prominent technologies, continued interest in relational databases such as PostgreSQL and MySQL, and developer interest in tools such as TypeScript, Go, Rust, and MongoDB. It also discusses respondent age and education, and recommends targeted upskilling and informed hiring decisions.

These are themes reported in the presentation, not independently verified rankings. In particular, the current-usage dashboard screenshot ranks C# first among the displayed languages, whereas the presentation describes JavaScript as the leader. Database rankings also differ between the presentation narrative and dashboard screenshot. The underlying aggregations should be reconciled before treating these rankings as definitive. Desired technologies represent survey preferences, not forecasts of actual adoption or job demand.

## Final deliverables

- [Final project report (PDF)](Module6_FinalAssignment%20Present%20your%20Findings/Data%20Analyst%20Capstone%20Template%202026%202.pdf)
- [Final presentation (PowerPoint)](Module6_FinalAssignment%20Present%20your%20Findings/Data%20Analyst%20Capstone%20Template%202026%202.pptx)
- [Dashboard export (PDF)](Module5_Building%20a%20Dashboard/Stack_Overflow_Dashboard.pdf)
- 24 Jupyter notebooks across the first four modules

## Running the notebooks locally

Install Python 3 and the required packages:

```bash
python -m pip install jupyter pandas numpy requests beautifulsoup4 matplotlib seaborn openpyxl pillow
python -m notebook
```

Open the notebooks in module order and execute their cells. Several notebooks download course datasets directly from IBM-hosted URLs. Some use `wget`, which may need to be installed separately or replaced with a Python download on Windows. Internet access is required for these resources. The notebooks are individual course labs rather than a single automated pipeline.

The raw survey CSV, SQLite database, and generated `job-postings.xlsx` are not included in this repository snapshot. The job-data API notebook contains code to generate the Excel file. Saved notebook outputs and the dashboard exports provide examples of the completed analysis. The notebooks have not been rerun as part of preparing this README.

## Data sources and acknowledgments

- Stack Overflow Developer Survey data distributed through the IBM course labs
- IBM Skills Network course-provided job-posting JSON and HTML datasets
- IBM Data Analyst Capstone, offered through Coursera

This is an educational portfolio project. Course-provided notebook templates and datasets belong to their respective rights holders; the learner's analysis and reporting are presented for demonstration. No claim is made that the survey was collected in 2026 merely because the report was prepared in 2026.

## Author

**Hafiz Muhammad Haris Attique**
