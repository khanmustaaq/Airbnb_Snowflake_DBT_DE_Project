# Hospitality Analytics Pipeline

**Snowflake · dbt Core · AWS S3 · SQL · Jinja**

An independent data engineering project that turns vacation rental bookings, property listings and host data into reusable analytical datasets. The pipeline uses a three-layer Medallion Architecture in Snowflake to prepare data for business intelligence, booking analysis, pricing insights and host performance reporting.

## Project at a glance

| Component | Implementation |
| --- | --- |
| Source entities | 3 — bookings, listings and hosts |
| Architecture | Bronze, Silver and Gold |
| dbt SQL models | 11 — 8 materialized models and 3 ephemeral models |
| Incremental models | 6 — 3 Bronze and 3 Silver |
| Dimension snapshots | 3 — bookings, listings and hosts |
| Gold outputs | One Big Table (OBT), fact table and 3 snapshot dimensions |
| Custom macros | 4 |
| Custom data tests | 1 warning-level source test |

Counts are based on the checked-in project configuration and SQL files; they are not performance benchmarks.

## Architecture

The intended upstream landing layer is AWS S3. Raw source tables are made available in Snowflake's `AIRBNB.STAGING` schema before dbt runs. This repository implements the Snowflake transformation layer; S3 upload, storage integration and COPY operations must be configured separately.

```mermaid
flowchart TD
    S3["AWS S3 · raw CSV files"] -. "External landing setup" .-> ST["Snowflake STAGING · 3 source tables"]
    subgraph B["Bronze · raw incremental models"]
        direction LR
        BB[bronze_bookings]
        BL[bronze_listings]
        BH[bronze_hosts]
    end
    subgraph S["Silver · cleaned and enriched"]
        direction LR
        SB[silver_bookings]
        SL[silver_listings]
        SH[silver_hosts]
    end
    subgraph G["Gold · analytical models"]
        O["OBT · consolidated bookings"]
        EB["bookings · ephemeral"]
        EL["listings · ephemeral"]
        EH["hosts · ephemeral"]
        DB["dim_bookings · SCD 2"]
        DL["dim_listings · SCD 2"]
        DH["dim_hosts · SCD 2"]
        F["fact · analytical measures"]
        O --> EB --> DB
        O --> EL --> DL --> F
        O --> EH --> DH --> F
        O --> F
    end
    ST --> BB --> SB --> O
    ST --> BL --> SL --> O
    ST --> BH --> SH --> O
    F --> BI["BI and ad hoc analytics"]
    O --> BI
    DB --> BI
```

The diagram represents the logical data flow. The OBT and fact models currently use fully qualified Snowflake table names rather than dbt `ref()` calls for their joins, so their dependencies must be sequenced explicitly.

## Data pipeline

### 1. Bronze — incremental ingestion

The source configuration registers three tables in Snowflake:

- `AIRBNB.STAGING.BOOKINGS`
- `AIRBNB.STAGING.LISTINGS`
- `AIRBNB.STAGING.HOSTS`

Each Bronze model copies its source records into the Bronze schema. On subsequent runs, it filters records using the maximum `CREATED_AT` value already present in its target:

```sql
{% if is_incremental() %}
where CREATED_AT > (
    select coalesce(max(CREATED_AT), '1900-01-01')
    from {{ this }}
)
{% endif %}
```

This watermark-based pattern avoids reprocessing older records when incoming data has a strictly increasing creation timestamp. The Bronze models have no configured unique key; the pattern is suited to append-oriented ingestion, not full change data capture.

### 2. Silver — data cleaning and business transformations

| Model | Transformation logic | Incremental unique key |
| --- | --- | --- |
| `silver_bookings` | Calculates total booking amount from nights booked, booking amount, cleaning fee and service fee | `BOOKING_ID` |
| `silver_listings` | Selects property attributes, location, capacity and nightly price; assigns price bands | `LISTING_ID` |
| `silver_hosts` | Standardizes host names and classifies response-rate quality | `HOST_ID` |

The models use dbt incremental materialization and unique keys for key-based updates on Snowflake. The Silver queries do not currently apply source-side incremental filters, so they can still scan the complete Bronze input during a run.

Example business calculation:

```sql
{{ multiply('NIGHTS_BOOKED', 'BOOKING_AMOUNT') }}
    + CLEANING_FEE + SERVICE_FEE AS TOTAL_AMOUNT
```

The listing price macro classifies nightly prices as low (below 100), medium (100 to below 200) or high (200 and above), in the source currency. Host response-rate bands use the thresholds 95, 80 and 60.

### 3. Gold — analytical data products

The Gold layer provides two complementary analytical approaches:

- **One Big Table:** a denormalized dataset combining bookings, listing attributes and host information for convenient reporting.
- **Fact and dimension design:** a fact-shaped table containing booking amounts, listing capacity, prices and host response rates, supported by three historical dimension snapshots.

The OBT uses Jinja configuration lists and loops to generate selected columns and left joins. It starts with bookings, joins listings on `LISTING_ID`, then joins hosts on `HOST_ID`.

```mermaid
flowchart LR
    B["Silver bookings"] -->|"LISTING_ID"| L["Silver listings"]
    L -->|"HOST_ID"| H["Silver hosts"]
    B --> O["Gold OBT"]
    L --> O
    H --> O
    O --> F["Gold fact"]
    O --> DB["dim_bookings"]
    O --> DL["dim_listings"]
    O --> DH["dim_hosts"]
    DL -->|"LISTING_ID"| F
    DH -->|"HOST_ID"| F
```

The fact currently joins the listing and host snapshot tables on business keys. The booking snapshot is a separate historical output, not a direct fact dependency. The intended fact grain is one row per booking; enforcing that grain across multiple historical dimension versions is a follow-up improvement.

## Slowly Changing Dimensions (SCD Type 2)

Three YAML-defined dbt snapshots use the timestamp strategy to retain historical versions:

| Snapshot | Business key | Configured change timestamp |
| --- | --- | --- |
| `dim_bookings` | `BOOKING_ID` | `CREATED_AT` |
| `dim_listings` | `LISTING_ID` | `LISTING_CREATED_AT` |
| `dim_hosts` | `HOST_ID` | `HOST_CREATED_AT` |

Each snapshot reads from an ephemeral model derived from the OBT. The snapshot configuration uses `9999-12-31` as the current-record end date.

Illustration of the snapshot history pattern:

| Business key | Attribute value | dbt_valid_from | dbt_valid_to |
| --- | --- | --- | --- |
| 101 | medium | 2025-01-01 | 2025-06-01 |
| 101 | high | 2025-06-01 | 9999-12-31 |

This is illustrative, not extracted project data. Accurate history requires a unique row per business key in the snapshot input and a timestamp that advances when the record changes.

## Reusable SQL with Jinja

| Macro | Purpose |
| --- | --- |
| `multiply` | Multiplies two expressions and rounds to two decimal places |
| `tag` | Categorizes listing prices into low, medium and high bands |
| `generate_schema_name` | Preserves explicit Bronze, Silver and Gold schema names |
| `trimmer` | Trims and uppercases a supplied template value |

Jinja loops in the Gold models also reduce repetitive column selection and join construction.

## Data quality

The custom SQL test `tests/source_tests.sql` checks the staging bookings table for null booking IDs. It is configured with warning severity, providing visibility without making the test a mandatory failure gate.

The project also declares source tables and incremental unique keys. These configurations are not substitutes for data quality tests. Additional uniqueness, not-null, referential integrity, freshness and reconciliation tests are planned improvements.

## Repository structure

```text
Airbnb_Snowflake_DBT_DE_Project/
├── aws_dbt_snowflake_project/
│   ├── analyses/
│   ├── macros/
│   │   ├── generate_schema_name.sql
│   │   ├── multiply.sql
│   │   ├── tag.sql
│   │   └── trimmer.sql
│   ├── models/
│   │   ├── sources/sources.yml
│   │   ├── bronze/                 # 3 incremental models
│   │   ├── silver/                 # 3 incremental models
│   │   └── gold/
│   │       ├── ephemeral/          # 3 snapshot input models
│   │       ├── obt.sql
│   │       └── fact.sql
│   ├── snapshots/                 # 3 SCD Type-2 definitions
│   ├── seeds/
│   ├── tests/source_tests.sql
│   ├── dbt_project.yml
│   └── profiles.yml              # replace with a secure local profile
├── .python-version
├── pyproject.toml
├── uv.lock
└── README.md
```

## Getting started

### Prerequisites

- Python 3.12 or later
- uv
- A Snowflake account, warehouse, role and database permissions
- Bookings, listings and hosts source data loaded into `AIRBNB.STAGING`
- AWS S3 and appropriate Snowflake storage integration if using S3 for initial landing

### 1. Install dependencies

```bash
git clone https://github.com/khanmustaaq/Airbnb_Snowflake_DBT_DE_Project.git
cd Airbnb_Snowflake_DBT_DE_Project
uv sync
```

The project declares dbt Core and the Snowflake adapter in `pyproject.toml`; the lockfile pins the dependency environment.

### 2. Configure Snowflake securely

Replace the checked-in profile with a secure local profile (keep actual credentials outside version control). Set the environment variables referenced here using your shell or secret manager.

```yaml
aws_dbt_snowflake_project:
  target: dev
  outputs:
    dev:
      type: snowflake
      account: "{{ env_var('SNOWFLAKE_ACCOUNT') }}"
      user: "{{ env_var('SNOWFLAKE_USER') }}"
      password: "{{ env_var('SNOWFLAKE_PASSWORD') }}"
      role: "{{ env_var('SNOWFLAKE_ROLE') }}"
      warehouse: "{{ env_var('SNOWFLAKE_WAREHOUSE') }}"
      database: AIRBNB
      schema: STAGING
      threads: 4
```

Use a least-privilege role. Keep the profile in your local dbt configuration directory or a private profiles directory and exclude any credential-bearing files from Git.

### 3. Prepare staging data

Create the database and staging schema if necessary, and load the raw datasets into their respective tables. For S3 landing, configure an authorized Snowflake external stage and CSV file format, then load the source files into the staging tables. The required columns are determined by the models in `models/silver/`.

Source CSV files and S3 ingestion SQL are not included in this repository, so this setup depends on your own source data and Snowflake environment.

### 4. Run the transformations

From the dbt project directory, run the following commands. These explicitly sequence the hard-coded Gold table dependencies.

```bash
cd aws_dbt_snowflake_project
uv run dbt debug
uv run dbt run --select path:models/bronze
uv run dbt run --select path:models/silver
uv run dbt run --select obt
uv run dbt snapshot
uv run dbt run --select fact
uv run dbt test
```

Ensure dbt reads your sanitized profile; if you use a different profile directory, supply `--profiles-dir` as needed. Review the run output before moving to the next stage.

### 5. Generate model documentation

```bash
uv run dbt docs generate
uv run dbt docs serve
```

## Example analytical use cases

The modeled data can support questions such as:

- How do booking amounts vary by city or property type?
- Which nightly price bands are associated with different booking patterns?
- How does host response-rate quality vary between property segments?
- How have listing or host attributes changed over time?

These are example analytical questions, not reported business findings.

## Engineering decisions and next steps

This project is a portfolio implementation of a cloud warehouse transformation architecture. It demonstrates incremental materialization, reusable business logic, dimensional modeling and snapshot-based history. It is not presented as a production-certified system or an Airbnb-owned platform.

## Author

**Mustaaq Ahmed Khan** — Data Engineer

- [GitHub](https://github.com/khanmustaaq)
- [Portfolio](https://mustaaq.info)
