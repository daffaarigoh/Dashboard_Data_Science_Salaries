# Data Science Salary Insights

An interactive Streamlit dashboard for exploring 14,838 salary records from data roles between 2020 and 2024.

![Dashboard with average salary, highest salary, and salary distributions by experience level and remote work ratio](docs/dashboard.webp)

## Why this project

An average salary hides a lot: levels differ widely, and a few very high salaries pull the number up. This dashboard shows the whole distribution, so people comparing data roles can see what is typical and what is an outlier.

## What the data shows

| Experience level | Records | Median salary | Mean salary |
|---|---:|---:|---:|
| Entry (EN) | 1,148 | $83,000 | $91,657 |
| Mid (MI) | 3,553 | $114,800 | $125,387 |
| Senior (SE) | 9,696 | $155,000 | $163,701 |
| Executive (EX) | 441 | $191,857 | $194,730 |

The mean is higher than the median at every level, which is why the dashboard shows both.

## Features

- Filters for experience level and remote work ratio, which update the key figures and charts
- Box plot by experience level and violin plot by remote work ratio
- Top 10 countries by average salary
- Yearly mean and median trend
- Summary statistics, a histogram, and the raw data

## Run it locally

Use **Python 3.11**. The pinned Streamlit version is older than the newest Python releases.

```bash
git clone https://github.com/daffaarigoh/Dashboard_Data_Science_Salaries.git
cd Dashboard_Data_Science_Salaries
python -m venv .venv
.venv\Scripts\activate        # macOS or Linux: source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

Then open http://localhost:8501.

## Files

| File | Content |
|---|---|
| `app.py` | The dashboard |
| `DataScience_salaries_2024.csv` | The salary records |
| `requirements.txt` | Python packages |

## Limitations

- Records are uneven: 65% are senior roles, and only 75 are from 2020. The yearly trend is weakest in the early years.
- Some countries have few records, so their average can depend on a handful of people.
- The figures describe the collected records. They are not a salary forecast.

## Built with

Python, Pandas, Plotly, and Streamlit.
