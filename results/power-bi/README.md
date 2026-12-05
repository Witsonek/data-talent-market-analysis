# Power BI Dashboard Results

This document describes the Power BI dashboard built on top of the validated PostgreSQL database `portfolio_data_jobs`. The dashboard has three pages. Its numbers come from the same 478 895 postings as the SQL and Python stages, so they can be checked against [`results/python/README.md`](../python/README.md).

The `.pbix` file is stored in the `power-bi` folder of the [project Google Drive folder](https://drive.google.com/drive/folders/1NIMxwh9M63p4NvJNOmcM3NqkFhnhacTO?usp=sharing). It is not kept in Git because of its binary format. Static exports of the pages are available in [`power-bi/screenshots/`](../../power-bi/screenshots/): [page 1](../../power-bi/screenshots/data-talent-market-analysis-1.pdf), [page 2](../../power-bi/screenshots/data-talent-market-analysis-2.pdf) and [page 3](../../power-bi/screenshots/data-talent-market-analysis-3.pdf).

---

## Page 1: Market Overview

Filters: job title, job country and month.

| Indicator | Value |
|---|---|
| Job postings | 478 895 |
| Companies | 98 372 |
| Remote jobs | 13.30 % |
| Median annual salary | 113 250 USD |

The postings per role chart is led by Data Engineer (129 thousand), Data Analyst (113 thousand) and Data Scientist (98 thousand). Senior Data Engineer (31 thousand) and Business Analyst (29 thousand) follow far behind. The top posting sources are LinkedIn (172 thousand), BeBee (52 thousand) and Indeed (34 thousand), followed by ZipRecruiter, Jooble, GrabJobs and Recruit.net.

The LinkedIn figure matches the sum of the labels `via LinkedIn` and `LinkedIn` from the Python results (149 955 + 22 340). The dashboard therefore merges source labels, which is a cleaning step that the raw data does not have.

The chart "Job Postings by Month" shows all postings per month, and its values add up to exactly 478 895. The series peaks in February (55 336), falls from September and reaches its lowest point in November (13 719). This drop may reflect how the data was collected and not a real change in hiring, so it should not be presented as a market trend without further checks.

## Page 2: Skills and Compensation

Filters: skill type and job role.

| Indicator | Value |
|---|---|
| Total skill count | 254 |
| Average skill count per job offer | 4.75 |
| Skill mention percentage | 85.62 % |

The top 10 most in-demand skills match the Python results: python (244 thousand), sql (240 thousand), aws (100 thousand), azure (94 thousand), tableau (74 thousand), spark, r and excel (72 thousand each), power bi (66 thousand) and java (51 thousand).

The value 4.75 skills per posting is calculated over all postings, including those with no skill (2 274 756 links divided by 478 895 postings). Python reports 5.55 because it uses only the 410 025 postings that have at least one skill. Both are correct and answer different questions, so the label should say which one it shows.

Among the ten most demanded skills, the highest pay is shown for spark (136 thousand USD), java (130 thousand), and aws, azure and python (125 thousand each). Excel is the lowest at 90 thousand and power bi follows at 100 thousand. The chart covers only the ten most demanded skills, so it does not show the skills with the largest premium, such as golang in the Python analysis.

Average salary by role is highest for Senior Data Scientist (156 thousand), Senior Data Engineer and Machine Learning Engineer (151 thousand each). Data Analyst is lowest at 92 thousand, with Business Analyst at 98 thousand. Salaries exist for only 4.25 % of postings, so these averages describe a small subset.

## Page 3: Geographical and Benefits Analysis

Filters: job source and month.

| Indicator | Value |
|---|---|
| Onsite average salary | 117 856 USD |
| Remote average salary | 132 080 USD |
| Unique countries | 160 |
| Health insurance mention | 12.84 % |

The United States dominates the country ranking with 140 thousand postings, followed by India (39 thousand), the United Kingdom (36 thousand), France (23 thousand) and Germany (19 thousand). Sudan appears in the top 10 with 11 thousand postings. A direct query in PostgreSQL confirms this value: `Sudan` has 10 688 postings (about 2.23 % of the dataset) and there is no separate row for South Sudan. The figure is therefore correct, but it most likely reflects how the source data was collected and not demand for data roles in Sudan. This interpretation has not been verified.

The ranking of countries by average salary is topped by Panama (219 thousand), Northern Mariana Islands (216 thousand) and Cayman Islands (208 thousand). These countries probably have very few postings with salary, so the ranking may show small samples and not real pay levels. A minimum sample size per country, like the 100-posting threshold used in the Python stage, would fix this.

The workplace donut shows 63 thousand remote postings (13.15 %) against 416 thousand non-remote ones (86.85 %). This matches the work-from-home flag in the Python results (62 995 postings, 13.15 %). The company table lists the ten largest employers, among them Capital One (2 484 postings, 86.88 % mention health insurance, 161 838 USD average salary), Insight Global and Walmart. Amazon shows 1 463 postings here and 1 453 in Python. The difference of 10 postings may come from grouping by company name in Power BI and by `company_id` in Python.

---

## What the dashboard can and cannot support

- The dashboard is suitable for exploring the structure of the observed market.
- Salary figures depend on the 4.25 % of postings that disclose annual pay.
- Salary rankings should use a minimum sample size and medians, to match the Python methodology.
- Averages in the dashboard differ from the medians in Python by design, for example the 113 250 USD median on page 1 versus the role averages on page 2.
