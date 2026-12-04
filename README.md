# DCAMM Capital Spending: Cost Overrun & Project Risk Dashboard

A data cleaning, modelling and Power BI project on capital construction spending managed by DCAMM, the Massachusetts Division of Capital Asset Management and Maintenance. It combines project records with payment records to track spending over time, measure cost overruns, and flag high-risk projects.

## Questions the project answers

- How much is being spent on construction, and how has that changed over the fiscal years?
- When in the fiscal year does spending happen?
- Which projects overran their costs, and by how much?
- Which projects combine a long construction time, high cost and high overrun, and so need attention?

## Data

| File | Contents |
|---|---|
| `DCAMM Capital Spending_Supporting Info for PBIX 2024Dec11.xlsx` | Project attributes: agency, location, construction type, procurement method, project phase, start and end dates, durations, and costs at 95% construction and at final |
| `CS_RS_EXP_plus_PID.xlsx` and `..._part2.xlsx` | Payment (expense) records by fiscal year and period, each tagged with a project ID |

The two payment files are stacked, then joined to the project attributes on project ID.

*Add the original source of the data and any licence terms here.*

## Pipeline (`DCAMM_DATA.ipynb`)

Written in Python (pandas) and run in Google Colab.

1. **Load and combine.** Read the project workbook and the two payment workbooks, and stack the payment files.
2. **Join.** Standardise column names, then left-join payments to projects on project ID. Joins on other keys were tried and rejected because the values did not match.
3. **Clean.**
   - Drop columns that are entirely empty or entirely "Unknown".
   - Drop columns with more than 80% missing values.
   - Fill remaining gaps with the most common value for text columns and the median for numeric columns.
4. **Explore.** Check missing values and summary statistics, and use box plots and histograms to look at the distribution and outliers of construction costs.
5. **Model.** Train a Random Forest regressor to predict cash expense amount, with scaling for numeric fields and one-hot encoding for categorical fields.
6. **Export.** Save the cleaned table as `Fully_Cleaned_Dataset.csv`, which feeds the dashboard.

### Model results

| Measure | Value |
|---|---|
| Algorithm | Random Forest (50 trees, max depth 10) |
| Train/test split | 80% / 20% |
| R² | 0.66 |
| Mean absolute error | about 49,600 |

The model is an exploratory benchmark and does not appear in the dashboard.

## Dashboard (`DCAMM_Dashboard.pbix`)

Built in Power BI, using the cleaned table as its single data source. The main **Dashboard** page contains:

- **KPI cards:** construction cost at 95% construction, construction cost at final, and construction duration in months.
- **Total spending:** a line chart of construction cost by fiscal year.
- **Fiscal period:** a column chart showing which periods carry the most spending.
- **Monthly spending trends:** a matrix of spending by fiscal year and period.
- **Cost overrun (%) by fiscal year:** a line chart showing how overruns have moved.
- **Project risk matrix:** a scatter chart of cost overrun against duration, sized by final cost, with one point per project.
- **High-risk projects:** a table of projects with their duration, final cost and overrun.
- **Filters:** fiscal year, department, cabinet, general location and project ID.

The file also has separate single-chart pages for the main visuals.

*Add screenshots of the dashboard here, for example `docs/dashboard.png`.*

## Key findings

*Add two or three findings here, for example the year with the highest overrun, the period with the most spending, or the projects that sit highest on the risk matrix.*

## How to reproduce

1. Open `DCAMM_DATA.ipynb` in Google Colab, or locally in Jupyter.
2. Upload the three Excel files when prompted, and update the file paths in the first cells if needed.
3. Run all cells to produce `Fully_Cleaned_Dataset.csv`.
4. Open `DCAMM_Dashboard.pbix` in Power BI Desktop, point the data source at the new CSV, and refresh.

Requirements: Python 3.10+, pandas, openpyxl, scikit-learn, matplotlib and seaborn, plus Power BI Desktop.

## Limitations

- Missing values are filled with the mode or median, which keeps the rows but can hide real gaps. Columns that were mostly missing were removed.
- The model uses many fields as inputs, including administrative identifiers, so its score should be read as a benchmark, not as a forecasting tool.
- The raw data files are not included in this repository.

## Author

[Your name] · [LinkedIn or email]
