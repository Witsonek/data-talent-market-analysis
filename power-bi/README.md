# Power BI Dashboard

This directory documents the Power BI reporting stage of the Data Talent Market Analysis project. The dashboard uses the validated PostgreSQL database `portfolio_data_jobs` (schema `data_jobs`) built in the earlier project stages, so its totals can be compared with the SQL and Python results.

The dashboard file (.pbix) is not stored in Git because of its binary format. It is available in the `power-bi` folder of the [project Google Drive folder](https://drive.google.com/drive/folders/1NIMxwh9M63p4NvJNOmcM3NqkFhnhacTO?usp=sharing).

## Dashboard pages

| Page | Focus | Filters |
|---|---|---|
| Market Overview | Number of postings, companies, remote share, median annual salary, postings by role, posting sources, monthly volume and a world map | Job title, job country, month |
| Skills and Compensation | Most demanded skills, skill coverage, degree mentions by role, pay by skill and by role | Skill type, job role |
| Geographical and Benefits Analysis | Countries by postings and salary, onsite and remote pay, health insurance mentions, largest employers, workplace type | Job source, month |

## Screenshots

Static exports of each page are stored in [`screenshots/`](screenshots/):

- [Page 1](screenshots/data-talent-market-analysis-1.pdf)
- [Page 2](screenshots/data-talent-market-analysis-2.pdf)
- [Page 3](screenshots/data-talent-market-analysis-3.pdf)

## Interpretation

A full description of the figures on each page, a comparison with the Python results and the known limitations of the dashboard are in [`../results/power-bi/README.md`](../results/power-bi/README.md).
