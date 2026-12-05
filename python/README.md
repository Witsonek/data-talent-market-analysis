# Python Analysis Stage

This directory contains the Python analysis stage of the **Data Talent Market Analysis** portfolio project.

The Python workflow connects to the validated PostgreSQL database prepared in the earlier project stage and performs reproducible exploratory analysis on top of a documented relational model.

Findings and output artefacts produced by this stage are described in [`results/python/`](../results/python/README.md).

---

## Objectives

The Python stage answers the following analytical questions:

- How complete and usable is the dataset after import and validation?
- How transparent is salary information across the observed postings?
- Which skills appear most often in the market, and which occur together?
- Which skills are associated with higher disclosed annual salaries?
- Which posting sources and companies dominate the observed dataset?
- How should remote-work and location signals be interpreted in a global dataset?

---

## Data source

The notebooks query the `portfolio_data_jobs` database, schema `data_jobs`, tables:

- `company_dim`
- `job_postings_fact`
- `skills_dim`
- `skills_job_dim`

The relational grain is preserved throughout the workflow. Metrics are always calculated at the correct level of detail. In particular, the bridge table `skills_job_dim` is never used as a direct substitute for job-posting counts.

---

## Notebook structure

| Notebook | Purpose |
|---|---|
| `01_database_connection_and_loading.ipynb` | Connects to PostgreSQL, loads tables, confirms structure. |
| `02_data_profile_and_quality_eda.ipynb` | Profiles date coverage, missing values and duplicates. |
| `03_salary_distribution_eda.ipynb` | Examines salary disclosure rates, distributions and outliers. |
| `04_skill_cooccurrence_and_salary_premium.ipynb` | Measures skill demand and common skill combinations, with a first look at salary premium. |
| `05_skill_salary_premium.ipynb` | Compares skill-level median annual salary against the overall median. |
| `06_market_sources_and_company_concentration.ipynb` | Profiles posting sources, companies and concentration patterns. |
| `07_geographic_accessibility_and_city_map.ipynb` | Evaluates remote indicators and parsed city candidates. |

Run notebooks in numerical order.

---

## Environment setup

The stage uses a local virtual environment. Required packages are listed in `requirements.txt`.

Database credentials are stored in a local `.env` file that must not be committed to Git:

```text
DB_HOST=localhost
DB_PORT=5432
DB_NAME=portfolio_data_jobs
DB_USER=postgres
DB_PASSWORD=your_local_password
```

---

## Reproducibility

1. Complete the SQL import and data-quality validation stage.
2. Create and activate a virtual environment.
3. Install the packages from `requirements.txt`.
4. Create a local `.env` file with database credentials.
5. Run notebooks in numerical order.

---

## Key interpretation rules

- **Grain matters.** Metrics are always calculated at the correct analytical level.
- **Salary results require caution.** Findings apply only to postings with disclosed salary values.
- **Association is not causation.** Skill co-occurrence and salary-premium results describe patterns, not causal mechanisms.
- **Geographic signals are approximate.** Remote flags and parsed locations are not a substitute for validated geographic data.
