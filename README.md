# Municipal Budget Lakehouse (2018–2021)

A reproducible data-engineering project that consolidates municipal revenue and spending records into a layered lakehouse. The project uses a **Bronze → Silver → Gold** architecture to make annual budget data easier to validate, compare, query and audit.

> **Project period:** 2018–2021  
> **Source publisher (as identified in the project presentation):** Ministry of Local Affairs and Environment  
> **Storage:** Delta Lake on local storage or S3-compatible object storage (SeaweedFS)  
> **Query engine:** DuckDB  
> **Author:** Taher Chaltout  
> **Academic year:** 2026–2027

---

## 1. Project overview

Municipal budget information is published in separate annual files. The files do not all use the same format or structure: the earlier releases are CSV files, while the later releases are Excel workbooks. This makes year-to-year analysis difficult unless the data is cleaned, standardised and modelled consistently.

This project builds a unified lakehouse that:

- ingests the eight annual revenue and spending files;
- preserves the ingested data in a Bronze layer;
- standardises and validates records in Silver;
- separates invalid records into a quarantine table instead of silently discarding them;
- builds a dimensional Gold model and analytical aggregates;
- supports incremental batch replacement and Delta Lake `MERGE` operations;
- records ingestion and transaction history for traceability; and
- demonstrates schema evolution, corrections, deletion, constraints and file optimisation.

The result is a reusable analytical foundation for exploring municipal budgets across four years.

## 2. Why municipal budgets matter

Municipal budget data can help assess:

- **Economic development:** how local financial resources support municipal development.
- **Public-service delivery:** how budget allocations relate to services such as water, sanitation and infrastructure.
- **Accountability:** whether budget forecasts and realised amounts can be compared transparently.
- **Regional equity:** how resources and budget execution differ across municipalities and governorates.

The lakehouse does not itself establish service quality or prove the causes of regional differences. It provides a consistent dataset that can support further analysis.

## 3. Analytical questions

The Gold layer is designed to answer the following questions.

| # | Analytical theme | Question | Main data needed |
|---|---|---|---|
| 1 | Budget health | Which municipalities have a deficit? | Revenue and spending amounts by municipality and year |
| 2 | Target achievement | Which governorates achieved their revenue targets? | Forecast/final and realised revenue, grouped by governorate |
| 3 | Scale and efficiency | Which municipalities have the largest budgets, and how efficiently do they execute them? | Budget totals and execution rates |
| 4 | Revenue drivers | Which revenue categories generate the most income? | Revenue amounts by category |
| 5 | Temporal evolution | How have revenues and spending evolved from 2018 to 2021? | Annual revenue and spending totals |
| 6 | Execution exceptions | Which municipalities or budget lines have unusually low or high execution rates? | Forecast and realised amounts, with exception thresholds |

### Interpretation notes

- A deficit result depends on the chosen definition of revenue and spending and on the aggregation level.
- Revenue execution should be calculated using a clearly identified denominator (for example, realised revenue divided by the selected forecast amount).
- Forecast values must not be described as realised income.
- An execution rate outside a chosen threshold is a **review flag**, not proof of an accounting error or fraud.
- Nominal growth rates are not adjusted for inflation, population or changes in municipal boundaries.

## 4. Data sources

The project uses eight files covering revenue and spending for 2018–2021. The source metadata shown in the project presentation identifies the publisher as the **Ministry of Local Affairs and Environment**, the period as **2018–2021**, and the licence as **Public Sphere**.

The exact canonical download URL is not reproduced in the supplied project material. Add and verify the official source-page URL before publishing this README or submitting the project. Confirm the licence wording against the original publisher page.

### 4.1 Source-file inventory

| Year | Dataset | Source file | Original format | Rows |
|---|---|---|---|---:|
| 2018 | Revenue | `Municipalites_recette2018.csv` | CSV | 2,905 |
| 2018 | Spending | `Municipalites_depenses2018.csv` | CSV | 1,402 |
| 2019 | Revenue | `Municipalites_recette2019.csv` | CSV | 2,942 |
| 2019 | Spending | `Municipalites_depenses2019.csv` | CSV | 1,398 |
| 2020 | Revenue | `Municipalites_recettes2020.xlsx` | XLSX | 16,297 |
| 2020 | Spending | `Municipalites_depenses2020.xlsx` | XLSX | 37,000 |
| 2021 | Revenue | `Budget2021_details_Recettes.xlsx` | XLSX | 14,398 |
| 2021 | Spending | `Budget2021_details_depenses.xlsx` | XLSX | 8,835 |
| **Total** | | **8 files** | **CSV + XLSX** | **85,177** |

### 4.2 Volume by year

| Year | Revenue rows | Spending rows | Total rows |
|---|---:|---:|---:|
| 2018 | 2,905 | 1,402 | 4,307 |
| 2019 | 2,942 | 1,398 | 4,340 |
| 2020 | 16,297 | 37,000 | 53,297 |
| 2021 | 14,398 | 8,835 | 23,233 |
| **Total** | **36,542** | **48,635** | **85,177** |

### 4.3 Source metadata

| Metadata | Value |
|---|---|
| Publisher | Ministry of Local Affairs and Environment |
| Coverage period | 2018–2021 |
| Initial formats | CSV (2018–2019), XLSX (2020–2021) |
| Licence shown in project material | Public Sphere |
| Official source URL | **To be added after verification** |

## 5. Technology stack

| Technology | Role in the project |
|---|---|
| Python | Ingestion, transformation and orchestration logic |
| Jupyter Notebook / JupyterLab | Interactive execution and demonstrations |
| PyArrow | Columnar data handling and data interchange |
| Delta Lake (`delta-rs` / `deltalake`) | ACID-style table operations, schema evolution, `MERGE`, history and maintenance |
| DuckDB | Analytical SQL queries over curated data |
| SeaweedFS (S3-compatible) | Object-storage option for Delta data |
| Docker Compose | Local service and environment orchestration |

The project can use local storage or an S3-compatible endpoint, depending on the environment configuration.

## 6. Architecture

The pipeline has three data layers.

```mermaid
flowchart LR
    A["Annual source files<br/>2018–2021 · CSV / XLSX"] --> B["Bronze<br/>Raw ingested Delta tables"]
    B --> C["Silver<br/>Typed and standardised facts"]
    C --> D["Quality checks"]
    D --> E["Valid records"]
    D --> Q["Quarantine<br/>Rejected records + reasons"]
    E --> F["Gold<br/>Dimensions, facts and aggregates"]
    F --> G["DuckDB<br/>Analytical SQL and results"]

    I["Ingestion metadata<br/>source file · batch ID · run details"] -.-> B
    H["Delta transaction history<br/>WRITE · MERGE · DELETE · OPTIMIZE"] -.-> B
    H -.-> C
    H -.-> F
```

### 6.1 Bronze layer — raw ingestion

Bronze stores the ingested source records with batch-level metadata.

Main characteristics:

- retains source-level information for traceability;
- records the source file and ingestion batch;
- supports re-running a year by replacing the corresponding batch;
- uses schema merge to accommodate newly appearing columns.

The initial ingestion contains **85,177 rows**:

| Bronze table | Rows |
|---|---:|
| Revenue | 36,542 |
| Spending | 48,635 |
| **Total** | **85,177** |

### 6.2 Silver layer — standardised and validated data

Silver converts source records into consistent typed facts and reference data.

Main tables:

- `fact_revenue`
- `fact_spending`
- `dim_municipality`
- `quarantine`

Quality processing includes type and required-field validation, key checks and recording rejected rows with their rejection reason. Warning-level values are retained and logged where the implemented rules treat them as warnings rather than hard failures.

Observed validation results:

| Dataset / year | Input rows | Valid rows | Quarantined |
|---|---:|---:|---:|
| Revenue 2018–2020 | 22,144 | 22,144 | 0 |
| Spending 2018–2021 | 48,635 | 48,635 | 0 |
| Revenue 2021 | 14,398 | 14,396 | 2 |
| **Total** | **85,177** | **85,175** | **2** |

The overall observed quarantine rate is:

\[
\frac{2}{85,177}\times100 \approx 0.00235\%
\]

### 6.3 Gold layer — analytical model

Gold provides a dimensional model and pre-aggregated tables for reporting and analysis.

| Gold table | Rows | Purpose |
|---|---:|---|
| `dim_municipality` | 350 | Municipality identifiers and geographic attributes |
| `dim_year` | 4 | Budget years |
| `dim_revenue_category` | 135 | Revenue classification |
| `dim_spending_section` | 73 | Spending classification |
| `fact_revenue` | 36,540 | Curated revenue line items |
| `fact_spending` | 48,635 | Curated spending line items |
| `budget_summary` | 1,400 | Budget summary aggregates |
| `revenue_by_category` | 11,782 | Revenue grouped by category |
| `spending_by_section` | 5,578 | Spending grouped by section |

### 6.4 Gold schema (Mermaid ER diagram)

```mermaid
erDiagram
    DIM_MUNICIPALITY ||--o{ FACT_REVENUE : identifies
    DIM_MUNICIPALITY ||--o{ FACT_SPENDING : identifies
    DIM_YEAR ||--o{ FACT_REVENUE : dates
    DIM_YEAR ||--o{ FACT_SPENDING : dates
    DIM_REVENUE_CATEGORY ||--o{ FACT_REVENUE : classifies
    DIM_SPENDING_SECTION ||--o{ FACT_SPENDING : classifies

    DIM_MUNICIPALITY {
        int municipality_key PK
        string municipality_code
        string municipality_name
        string governorate
    }

    DIM_YEAR {
        int year_key PK
        int year
        string batch_id
    }

    DIM_REVENUE_CATEGORY {
        int revenue_category_key PK
        string title
        string category
        string article
    }

    DIM_SPENDING_SECTION {
        int spending_section_key PK
        string title
        string section
        string article
    }

    FACT_REVENUE {
        int municipality_key FK
        int year_key FK
        int revenue_category_key FK
        decimal forecast
        decimal final_amount
        decimal realized
        string line_id
        string batch_id
    }

    FACT_SPENDING {
        int municipality_key FK
        int year_key FK
        int spending_section_key FK
        decimal forecast
        decimal final_amount
        decimal realized
        string line_id
        string batch_id
    }
```

The diagram shows the logical analytical relationships. Use the actual column names in the implementation if they differ from these descriptive names.

## 7. Data lineage and incremental processing

Each ingestion batch is associated with metadata such as its source file, stream or dataset, batch identifier, row count and table version. This makes it possible to trace a curated record back to the ingestion process that produced it.

The project demonstrates batch-level replacement and incremental updates:

1. Read the source file for a given year and dataset.
2. Standardise its columns and attach batch metadata.
3. Write the batch to Bronze.
4. Validate and transform records into Silver.
5. Store rejected records and their reasons in quarantine.
6. Merge valid records into the curated tables.
7. Refresh the Gold model and analytical aggregates.

A re-run should replace only the intended batch rather than duplicating all previously ingested records.

## 8. Demonstrations

The project includes six demonstrations in `04_lakehouse_demos.ipynb`.

| # | Demonstration | What it verifies | Observed result |
|---|---|---|---|
| 1 | Schema evolution | Handling new columns in later annual releases | 2021 added 14 revenue columns and 8 spending columns |
| 2 | Correction with `MERGE` | Updating existing records without inserting duplicates | 20 revenue rows updated; 0 inserted |
| 3 | Erasure and `VACUUM` | Deleting selected records and removing obsolete files | 98 revenue and 94 spending rows deleted for the simulated request |
| 4 | Constraints and atomicity | Rejecting invalid data without partially committing a write | Delta version stayed 9 → 9; row count stayed 36,442 → 36,442 |
| 5 | Transaction history | Inspecting table operations over time | WRITE, MERGE, DELETE, ADD CONSTRAINT, OPTIMIZE and VACUUM observed |
| 6 | Compaction and Z-order | Reducing file count and improving a filtered query in a sandbox | Files: 40 → 7 → 6; median query: 13.1 → 8.4 → 8.0 ms |

### Important notes about the demonstrations

- The correction batch `2021-corr1` is simulated; it is not presented as an official correction from the source publisher.
- The erasure request `DSR-2026-001` is a demonstration using municipality identifier `1522`, not evidence of a real-world personal-data request.
- `VACUUM` can make older table versions unreadable by physically deleting files. Retention settings should be considered carefully.
- The compaction and Z-order measurements were taken on a **48,541-row sandbox copy**, not a production-scale benchmark.

## 9. Analytical results

The following results were observed from the project's executed analytical outputs.

### 9.1 Budget health

- The 2021 deficit query returned **zero municipalities** under the implemented aggregation and deficit definition.
- This result should not be interpreted as a full financial audit. It depends on the selected revenue and spending fields and the query's aggregation logic.

### 9.2 Revenue target achievement

The governorate-level output contains **96 governorate-year combinations**.

Selected 2021 revenue execution results:

| Governorate | Revenue execution |
|---|---:|
| Medenine | 108.23% |
| Ben Arous | 97.93% |
| Sfax | 97.05% |

Values above 100% indicate realised revenue above the selected target denominator. Confirm the exact denominator in the analytical query when comparing results.

### 9.3 Largest municipal budgets

Selected 2021 municipal budget totals:

| Municipality | Approximate budget |
|---|---:|
| Tunis Capital | 200.3 million |
| Ariana | 83.5 million |
| Sfax | 75.7 million |

These are approximate values from the executed query output.

### 9.4 Revenue drivers

The top 2021 forecast categories included:

| Revenue category | Approximate forecast |
|---|---:|
| Savings / other resources | 632 million |
| Equipment grants | 600 million |
| State operating transfers | 470 million |

**These are forecast values, not realised revenue.** Keep that distinction in charts, reports and conclusions.

### 9.5 Temporal evolution

Year-over-year changes in the aggregated outputs:

| Year | Revenue growth | Spending growth |
|---|---:|---:|
| 2019 | +14.44% | +13.35% |
| 2020 | +3.51% | −1.37% |
| 2021 | +16.05% | +13.34% |

These are nominal growth rates. They are not adjusted for inflation, population changes or changes in source coverage.

### 9.6 Execution exceptions

The implemented thresholds identified **574 cases** with execution below 50% or above 150%.

These cases are candidates for further review. They do not, by themselves, establish incorrect reporting, misuse of funds or fraud.

## 10. Repository contents

The project is organised around source files, notebooks, configuration and generated lakehouse data. The exact directory names may vary between local environments.

A suggested high-level layout is:

```text
municipal-budget-lakehouse/
├── data/
│   ├── source/                 # Original annual CSV and XLSX files
│   └── outputs/                # Optional exported query results
├── notebooks/
│   ├── 01_...ipynb             # Ingestion and exploration
│   ├── 02_...ipynb             # Silver transformations and validation
│   ├── 03_...ipynb             # Gold model and analytical queries
│   └── 04_lakehouse_demos.ipynb
├── lakehouse/                  # Local Delta tables, if stored in the repo
├── docker-compose.yml
├── requirements.txt
├── .env.example
└── README.md
```

Do not commit actual credentials or private `.env` files. Keep only a safe `.env.example` with placeholder values.

## 11. Installation and execution

The following is a general setup sequence. Use the exact service names, environment variables and notebook paths defined in the repository's `docker-compose.yml`, `.env.example` and notebooks.

### Prerequisites

- Python version supported by the project's `requirements.txt`
- Docker Engine and Docker Compose (if using the containerised storage service)
- Git
- JupyterLab or Jupyter Notebook
- Sufficient local disk space for source files and Delta table versions

### Clone the repository

```bash
git clone <REPOSITORY_URL>
cd municipal-budget-lakehouse
```

### Create and activate a virtual environment

Linux / macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Windows PowerShell:

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

### Install Python dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Configure environment variables

Create a local `.env` file based on the provided example:

```bash
cp .env.example .env
```

Review the storage endpoint, bucket, access credentials and local paths. Do not publish real credentials.

### Start the storage service (if required)

```bash
docker compose up -d
docker compose ps
```

Check the actual Compose file for the service names and ports configured by the project.

### Launch JupyterLab

```bash
jupyter lab
```

Open the notebooks and execute them in the documented order: ingestion first, then Silver transformations and validation, then Gold modelling and analytical queries, followed by the demonstrations.

> **Reproducibility:** Run the notebooks in order in a clean environment. If tables already exist, inspect the batch IDs and table versions before re-running write, delete, `VACUUM` or demo cells.

## 12. Data quality and validation summary

| Check / measure | Observed outcome |
|---|---|
| Total source rows ingested | 85,177 |
| Valid Silver rows | 85,175 |
| Quarantined rows | 2 |
| Quarantine rate | ~0.00235% |
| Gold municipality dimension | 350 rows |
| Gold year dimension | 4 rows |
| Orphan-key check | Zero orphan keys reported |
| Aggregate reconciliation | Aggregates reported as reconciling to Silver facts |
| Atomicity demo | Invalid batch rejected; version and row count unchanged |

The results above describe the observed project outputs. They do not replace independent validation of the original source files or a financial audit.

## 13. Limitations and future improvements

### Current limitations

- The dataset contains approximately 85 thousand source rows; production-scale performance has not been established.
- Concurrent writes to the same Delta table may conflict and require job coordination or retry logic.
- A local `.env` file is suitable for a prototype but should be replaced by a managed secrets solution in production.
- `VACUUM` can permanently remove files needed to read older table versions.
- Partitioning and file layout that work for this dataset may not be optimal at larger scale.
- The original source publisher's canonical download URL should be documented and verified.
- The exact licence wording should be checked against the publisher's source page before redistribution.

### Possible next steps

- Add automated tests for schema, uniqueness, referential integrity and aggregate reconciliation.
- Add a documented data dictionary with source-to-target column mappings.
- Record source URLs, download dates, checksums and licence metadata in the ingestion log.
- Add scheduled orchestration and monitoring for failed or delayed batches.
- Benchmark larger datasets and concurrent writer behaviour.
- Add dashboards for execution rates, municipal comparisons and temporal trends.
- Define and document a retention policy before using `VACUUM` in a shared environment.

## 14. Responsible interpretation

This project is an analytical data platform, not an audit or an evaluation of individual municipalities. Results should be interpreted with attention to source definitions, missing fields, classification changes and the difference between forecast, final and realised amounts. Comparisons across years should also consider changes in source structure and coverage.

## 15. Acknowledgements and project information

**Project:** Municipal Budget Lakehouse (2018–2021)  
**Author:** Taher Chaltout  
**Academic year:** 2026–2027  
**Source publisher identified in project material:** Ministry of Local Affairs and Environment

Before final publication, add the repository URL, verified official dataset landing-page URL, and any required institutional or team acknowledgements.
