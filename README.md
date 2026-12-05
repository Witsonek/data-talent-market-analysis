# Data Talent Market Analysis

Portfolio project for analysing demand, skills, remote-work opportunities and salary transparency in the global data-job market.

The analysis covers 478 895 observed job postings labelled as 2024 data, stored in a validated PostgreSQL database and examined in three stages: SQL, Python and Power BI.

## Project status

All three analytical stages are complete. The repository documents the full path from raw source files to final results:

1. PostgreSQL import and data-quality validation.
2. SQL analysis of role demand, skills, remote work and salary transparency.
3. Python exploratory analysis of data quality, salaries, skill co-occurrence, salary premium, posting sources and location signals.
4. Power BI dashboard with three pages: Market Overview, Skills and Compensation, Geographical and Benefits Analysis.

## Objectives

- Build a reproducible PostgreSQL data source.
- Validate row-level and relational data quality before analysis.
- Analyse demand by data role, skill requirements, location, remote work and salary information.
- Document the limits of the data, in particular the low share of postings with a disclosed salary.

## Technology

- PostgreSQL 18 and SQL for the data model, validation and role-level analysis.
- Python (pandas, SQLAlchemy, matplotlib, seaborn, Jupyter) for exploratory analysis.
- Power BI for the interactive dashboard.

## Data model

- `company_dim`: one row per company.
- `job_postings_fact`: one row per job posting.
- `skills_dim`: one row per unique skill.
- `skills_job_dim`: one row per job-posting-to-skill assignment.

`skills_job_dim` resolves the many-to-many relationship between job postings and skills through the composite primary key `(job_id, skill_id)`.

## Repository layout

```text
data/       Data documentation; source CSV files are excluded from Git.
sql/        PostgreSQL schema, validation and analysis scripts.
python/     Jupyter notebooks and environment description.
power-bi/   Power BI documentation and dashboard screenshots.
results/    Documented results of each stage.
```

## Results

| Stage | Documentation |
|---|---|
| SQL | [`results/sql/README.md`](results/sql/README.md) |
| Python | [`results/python/README.md`](results/python/README.md) |
| Power BI | [`results/power-bi/README.md`](results/power-bi/README.md) |

Each stage has its own README that explains the method: [`sql/README.md`](sql/README.md), [`python/README.md`](python/README.md) and [`power-bi/README.md`](power-bi/README.md).

## Scope

The imported dataset contains global data-job postings from 2024. The project does not reuse numerical findings from the course materials that inspired the dataset. All results are generated from this database and documented in `results/`.

Salary findings describe only the 4.25 % of postings with a disclosed annual salary. They should be read as patterns in the observed postings and not as a picture of the whole labour market.

## Reproducibility

1. Create the `portfolio_data_jobs` database locally.
2. Run `sql/00_schema.sql`.
3. Import source CSV files into the tables in the dependency order described in `data/README.md`.
4. Run `sql/01_data_quality_checks.sql` and retain the outputs.
5. Run the SQL scripts `02` to `07` and compare the outputs with `results/sql/`.
6. Run the notebooks in `python/notebooks/` in numerical order.
7. Open the Power BI file from Google Drive and point it to the same database.

## Data access

Raw source files are not committed to Git because of their size. The Power BI dashboard file (.pbix) is also stored on Google Drive due to its binary format and size.

Both are available in the project Google Drive folder:

[Open the project folder in Google Drive](https://drive.google.com/drive/folders/1NIMxwh9M63p4NvJNOmcM3NqkFhnhacTO?usp=sharing)

The folder is organised as follows:

```text
Data Talent Market Analysis/
├── data/       Source CSV files used to build the PostgreSQL database.
└── power-bi/   Power BI dashboard file (.pbix).
```

Access is provided for viewing and downloading.

## Acknowledgements

This project was inspired by Luke Barousse's Data Analyst learning materials and the [How I Would Learn to be a Data Analyst](https://www.youtube.com/watch?v=TFFzNjWkhDk&list=PL_CkpxkuPiT-RJ7zBfHVWwgltEWIVwrwb) course series.

The portfolio implementation is an independent project. It uses a documented PostgreSQL data model, its own data-quality validation process, and independently produced analysis outputs. Course materials are acknowledged as educational inspiration and are not presented as original work.
