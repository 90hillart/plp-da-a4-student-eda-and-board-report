# PLP Data Analysis Assignment 4
## Student Performance EDA & Duka Electronics Board Report

**Student:** Hillary Wekesa  
**GitHub:** [@90hillart](https://github.com/90hillart)  
**Cohort:** 1 Million Devs for Africa Data Analysis Cohort  
**Assignment:** PLP Data Analysis — Assignment 4

---

## Project Overview

This project presents two practical data analysis engagements using Python:

1. **Student Performance Exploratory Data Analysis (EDA):** Investigates student academic performance, attendance, study habits, and demographic characteristics to identify patterns and potential relationships influencing academic outcomes.

2. **Duka Electronics Board Report:** Analyses six months of generated retail sales data to evaluate revenue performance, compare branches and products, and communicate business insights through visualisations and a management-focused board report.

The project demonstrates data generation, data cleaning, exploratory analysis, statistical summaries, visualisation, business interpretation, and data storytelling.

---

## Project Deliverables

| File / Folder | Description |
|---|---|
| `student_eda.ipynb` | Student performance exploratory data analysis |
| `board_report.ipynb` | Duka Electronics sales analysis and board narrative |
| `generate_data.py` | Python scripts for generating both datasets |
| `data/` | Generated CSV datasets and filtered premium online orders |
| `figures/` | Student EDA visualisations and Duka chart makeovers |
| `reports/duka_board_report.png` | One-page visual board report |
| `reports/eda_findings.txt` | Summary of calculated EDA findings |
| `dashboard.md` | Looker Studio dashboard publication information |
| `dashboard_screenshots/` | Screenshots documenting the published dashboard |
| `requirements.txt` | Python project dependencies |

---

## Technologies and Tools

- **Python** — data analysis and processing
- **Pandas** — data manipulation and analysis
- **NumPy** — numerical operations and dataset generation
- **Matplotlib / Seaborn** — data visualisation
- **Jupyter Notebook** — interactive analysis
- **Google Looker Studio** — interactive dashboard reporting
- **Git & GitHub** — version control and project submission

---

## Engagement 1: Student Performance EDA

### Objective

Explore academic performance across 1,200 generated student records and investigate how attendance, study hours, school type, gender, and county relate to academic outcomes.

### Dataset characteristics

- **Records:** 1,200 students
- **Random seed:** 55
- **Counties:** Nairobi, Kisumu, Nakuru, Mombasa, and Nyeri, plus Turkana
- **School types:** Public and Private
- **Subjects:** Mathematics, English, and Science

### Analysis performed

- Dataset structure, data types, and missing-value inspection
- Univariate analysis of academic scores and student characteristics
- Bivariate analysis of attendance, study hours, and average scores
- Multivariate analysis across student characteristics
- Subject performance comparisons
- Quartile summaries and performance bands
- Correlation analysis
- Hypothesis exploration and interpretation
- Findings, recommendations, and limitations

### Key findings

- Mean student average score: **72.01**
- Median student average score: **71.67**
- Attendance-to-average-score correlation: **0.359**
- Study-hours-to-average-score correlation: **0.704**

These results indicate a stronger positive association between study hours and average scores than between attendance and average scores in this generated dataset. Correlation does not establish causation.

---

## Engagement 2: Duka Electronics Board Report

### Objective

Analyse Duka Electronics' sales performance and provide management-oriented insights into revenue trends, product performance, sales channels, and branch contributions.

### Dataset characteristics

- **Orders:** 1,000
- **Random seed:** 2026
- **Reporting period:** 1 January – 29 June 2026
- **Branches:** Nairobi, Mombasa, Kisumu, Nakuru, and Eldoret
- **Products:** Phone, Laptop, Headphones, Tablet, and Charger
- **Sales channels:** In-store, Online, and Phone order

### Analysis performed

- Revenue calculation and aggregation
- Branch-level sales comparisons
- Product revenue and unit-volume analysis
- Sales channel comparisons
- Monthly revenue trends
- Weekday and weekend performance analysis
- Chart design improvement and visual storytelling
- Management findings and recommendations

### Key business findings

| Performance indicator | Finding |
|---|---|
| Total revenue | KES 71,792,500 |
| Highest-revenue branch | Nairobi |
| Nairobi revenue | KES 26,106,100 |
| Lowest-revenue branch | Eldoret |
| Eldoret revenue | KES 8,844,200 |
| Highest-revenue product | Laptop |
| Highest-unit product | Tablet |
| Best-performing month | April 2026 |
| Lowest-performing month | June 2026 |

---

## Board Summary

Duka Electronics recorded KES 71,792,500 in generated sales revenue across 1,000 orders during the first six months of 2026. Nairobi was the leading branch, while Eldoret recorded the lowest revenue. Laptops contributed the highest product revenue, whereas tablets recorded the highest unit volume.

The monthly analysis identified April as the strongest month and June as the weakest. Management should investigate the factors behind these differences, review branch-level performance, and align inventory planning with product demand.

The findings provide a basis for operational and commercial decisions. However, revenue should not be confused with profit. Product costs, operating expenses, margins, returns, inventory levels, and marketing expenditure were not included in the generated dataset. These should be considered before implementing major business decisions.

---

## Looker Studio Interactive Dashboard

The Duka Electronics sales analysis is also presented through an interactive Google Looker Studio dashboard.

**[View the Duka Electronics Sales Dashboard](https://datastudio.google.com/reporting/5b8b796a-b6df-4e11-aed6-94188ea8146a)**

The dashboard provides a visual overview of sales performance and enables viewers to explore the available reporting dimensions.

*Note: Public viewing access must be enabled in Looker Studio for reviewers to access the report.*

---

## Data Provenance

Both datasets were generated using the exact Python practical generator code supplied for this assignment.

| Dataset | Records | Random seed |
|---|---:|---:|
| Student Performance | 1,200 | 55 |
| Duka Electronics Sales | 1,000 | 2026 |

The Duka Electronics generator produces the following columns:

`order_id`, `order_date`, `branch`, `product`, `quantity`, `channel`, and `unit_price`.

The supplied generator does not create a `region` column. Revenue is derived during the analysis by multiplying quantity by unit price.

These are synthetic datasets created for educational analysis and should not be interpreted as actual student records or real business transactions.

---

## Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/90hillart/plp-da-a4-student-eda-and-board-report.git
```

### 2. Navigate into the project folder

```bash
cd plp-da-a4-student-eda-and-board-report
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the virtual environment

**Windows PowerShell:**

```powershell
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
source .venv/bin/activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Generate the datasets

```bash
python generate_data.py
```

### 7. Launch JupyterLab

```bash
jupyter lab
```

Open and execute each notebook from top to bottom:

- `student_eda.ipynb`
- `board_report.ipynb`

---

## Project Limitations

- The datasets are synthetically generated and do not represent real-world records.
- Correlation results indicate association, not causation.
- The Duka analysis measures revenue, not net profit.
- The dataset does not include product costs, expenses, returns, or marketing expenditure.
- Findings are limited to the variables and reporting period available in the generated datasets.

---

## Author

**Hillary Wekesa**  
Data Science Student | Python | Data Analysis | Data Visualisation

GitHub: [github.com/90hillart](https://github.com/90hillart)

**PLP — 1 Million Devs for Africa Data Analysis Cohort**

---

*End of Assignment 4 Project Documentation.*
