# Bike Sharing Demand Analysis

An end-to-end data analytics project exploring bike-sharing rental demand using Python and Microsoft Power BI.

## 1. Project Overview

This project analyses historical bike-sharing data to identify rental demand patterns, customer behaviour and environmental factors associated with bike rental activity.

The analysis uses Python for data cleaning and exploratory data analysis (EDA), followed by Microsoft Power BI for interactive dashboard development.

## 2. Project Objectives

- Examine overall bike rental demand and distribution.
- Analyse rental patterns across different hours, weekdays and months.
- Compare registered and casual customer rental behaviour.
- Investigate relationships between weather conditions and rental demand.
- Develop an interactive Power BI dashboard to communicate analytical findings.

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and preprocessing |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Jupyter Notebook | Analytical workflow |
| Microsoft Power BI | Interactive dashboard development |

## 4. Project Workflow

1. Data acquisition and inspection.
2. Data cleaning and preparation.
3. Feature engineering and categorical labelling.
4. Exploratory data analysis.
5. Statistical summaries and visualisation.
6. Power BI dashboard development.
7. Interpretation of analytical findings.

## 5. Dataset

The project uses the Bike Sharing Dataset from the UCI Machine Learning Repository.

The hourly dataset contains 17,379 observations.

The main variables include:
- Date and time information
- Season and weather conditions
- Temperature, humidity and windspeed
- Casual and registered rentals
- Total bike rental count

The processed dataset includes additional engineered variables to support the analysis.

**Original dataset:** https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset

## 6. Exploratory Data Analysis

The Python analysis covers:

- Overall rental demand distribution
- Hourly rental patterns
- Weekday and weekend comparisons
- Seasonal and monthly rental trends
- Yearly demand comparisons
- Weather-related rental patterns
- Customer type contributions
- Temperature, humidity and windspeed relationships
- Correlation analysis

The generated visualisations are available in `outputs/charts/eda/`.

## Key Analytical Findings

The analysis identified several patterns in bike-sharing demand:

### 1. Customer Contribution
- Registered customers contributed approximately 81.17% of total bike rentals.
- Casual customers accounted for approximately 18.83%.

### 2. Customer Usage Patterns
- Registered customers demonstrated higher rental activity on weekdays.
- Casual customer activity increased during weekends.
- Registered customer rental activity peaked around 5 PM, while casual customer activity peaked around 2 PM.

### 3. Environmental Factors
- Temperature showed a moderate positive correlation with rental demand (r = 0.40).
- Humidity showed a moderate negative correlation (r = -0.32).
- Windspeed showed a very weak positive correlation (r = 0.09).

### 4. Business Recommendations
- Develop targeted weekend promotions to attract casual customers.
- Introduce membership campaigns to encourage casual customers to become registered members.
- Consider peak-hour bicycle availability when planning operational capacity.
- Monitor weather conditions when forecasting rental demand.

*Note: Correlation indicates association, not causation.*

## 7. Power BI Dashboard

The project includes a three-page interactive dashboard.

### Page 1 – Executive Overview

Provides an overview of rental performance through key performance indicators and rental demand trends.

![Executive Overview](dashboard/Power%20BI/screenshots/01_executive_overview.png)

### Page 2 – Customer Behaviour

Explores differences between registered and casual rental behaviour, including weekday, weekend and hourly patterns.

![Customer Behaviour](dashboard/Power%20BI/screenshots/02_customer_behaviour.png)

### Page 3 – Environmental Analysis

Examines relationships between environmental conditions and bike rental demand, including temperature, humidity and windspeed.

![Environmental Analysis](dashboard/Power%20BI/screenshots/03_environmental_analysis.png)

The editable Power BI file is available at:

`dashboard/Power BI/Bike Sharing Dashboard.pbix`

## 8. Repository Structure

```text
Bike Sharing Demand Analysis/
│
├── dashboard/
│   └── Power BI/
│       ├── Bike Sharing Dashboard.pbix
│       └── screenshots/
│
├── data/
│   ├── raw/
│   │   └── hour.csv
│   └── processed/
│       └── bike_sharing_cleaned.csv
│
├── notebooks/
│   ├── 01_data_cleaning_and_preparation.ipynb
│   └── 02_exploratory_data_analysis.ipynb
│
├── outputs/
│   ├── charts/
│   │   └── eda/
│   └── reports/
│
├── .gitignore
├── requirements.txt
└── README.md
```

## 9. Installation and Usage

Clone the repository:

```bash
git clone https://github.com/rubyy-n0/bike-sharing-demand-analysis.git
cd bike-sharing-demand-analysis
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the environment on Windows:

```bash
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Open the notebooks using Jupyter Notebook or VS Code.

Run the data cleaning notebook before running the EDA notebook.

Open the `.pbix` file using Microsoft Power BI Desktop to explore the dashboard.

## 10. Project Outcomes

This project demonstrates an end-to-end analytical workflow, including:

- Data preparation using Python.
- Exploratory and statistical data analysis.
- Data visualisation and interpretation.
- Interactive dashboard development using Power BI.
- Organisation and documentation of analytical deliverables.

## 11. Author
HNIN SHWE YEE HTUN
* GitHub: https://github.com/rubyy-n0

