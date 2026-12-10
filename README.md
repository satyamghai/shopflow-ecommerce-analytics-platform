# ShopFlow – E-Commerce Analytics Platform

An end-to-end e-commerce data engineering project built using **dbt and Databricks**. The platform transforms raw customer, order, product, and order-item data into analytics-ready datasets using a Medallion Architecture.

The project supports local dbt execution and automated Databricks deployment through GitHub Actions and Databricks Asset Bundles.

## Architecture – Medallion Layers

The project follows a Bronze, Silver, and Gold architecture using separate schemas in the `workspace` catalog.

- **Bronze (`bronze`):** Raw data loaded from CSV seed files for customers, orders, products, and order items.
- **Silver (`silver`):** Staging views for orders, order items, and products, along with intermediate transformation models. Customer history is managed directly through a dbt snapshot.
- **Gold (`gold`):** Analytics-ready models, including `fct_orders`, `fct_order_items`, `dim_products`, and `scd_customers`.

### Key dbt Concepts Implemented

- **Incremental Models:** `fct_orders` and `fct_order_items` use the `merge` strategy to process new and changed records.
- **Slowly Changing Dimension (Type 2):** The `scd_customers` snapshot tracks historical customer attribute changes using `dbt_valid_from` and `dbt_valid_to`.
- **Exposures:** Document downstream consumers such as dashboards and product analytics.
- **Hooks:** `on-run-start` and `on-run-end` hooks in `dbt_project.yml` support run logging.
- **Data Quality Tests:** Generic tests (`unique`, `not_null`, `relationships`, `accepted_values`) and singular SQL tests for business rules such as non-negative revenue, valid emails, positive quantities, and product prices.

## Prerequisites

- Python 3.12 recommended.
- Databricks workspace with a SQL Warehouse or supported compute.
- Databricks workspace host, SQL Warehouse HTTP path, and access token (or OAuth credentials).
- Git.

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/satyamghai/shopflow-ecommerce-analytics-platform.git

cd shopflow-ecommerce-analytics-platform
```

### 2. Install Dependencies

```bash
python -m venv venv
```

Activate the virtual environment and install the requirements:

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

**macOS/Linux:**

```bash
source venv/bin/activate
pip install -r requirements.txt
```

### 3. Configure Databricks Connection

Copy `profiles.yml.example` to `profiles.yml` in the project directory, or configure your dbt profile in `~/.dbt/profiles.yml`.

Set the following connection details:

- `host`: Your Databricks workspace URL.
- `http_path`: SQL Warehouse HTTP path.
- `token`: Databricks access token.

For the project-level profile, configure credentials through environment variables rather than hardcoding secrets.

Example environment variables:

```bash
export DATABRICKS_HTTP_PATH="/sql/1.0/warehouses/YOUR_WAREHOUSE_ID"
export DATABRICKS_TOKEN="YOUR_TOKEN"
```

On Windows PowerShell:

```powershell
$env:DATABRICKS_HTTP_PATH="/sql/1.0/warehouses/YOUR_WAREHOUSE_ID"
$env:DATABRICKS_TOKEN="YOUR_TOKEN"
```

If using the project-level profile, set:

```bash
DBT_PROFILES_DIR=.
```

### 4. Install Packages and Run the Pipeline

Run the following commands in sequence:

```bash
dbt deps
dbt seed
dbt snapshot
dbt run
dbt test
```

**Execution order:**

1. `dbt deps` – Installs dbt packages.
2. `dbt seed` – Loads CSV seed files into the Bronze layer.
3. `dbt snapshot` – Captures customer records and tracks historical changes.
4. `dbt run` – Builds staging, intermediate, and Gold models.
5. `dbt test` – Executes data quality tests.

If using a project-level profile, prefix the dbt commands with `DBT_PROFILES_DIR=.` (or set the equivalent environment variable in PowerShell).

## Understanding SCD Type 2

The customer seed contains the current customer records. The dbt snapshot maintains historical versions of customer attributes when changes are detected across snapshot runs.

For example:

| Customer | Email | Valid To |
|---|---|---|
| cust_001 | Previous email | Historical timestamp |
| cust_001 | Updated email | NULL |

A `NULL` value in `dbt_valid_to` identifies the current version. Previous versions remain available for historical analysis.

This allows the project to preserve customer history without storing multiple customer versions in the original CSV seed.

## Project Structure

```text
seeds/                  # Raw CSV seed files
models/
  staging/              # Silver staging models
  intermediate/         # Silver intermediate models
  marts/
    core/               # Gold analytics models
snapshots/              # SCD Type 2 customer snapshot
tests/                  # Generic and singular data tests
macros/                 # Custom dbt macros
resources/              # Databricks Asset Bundle job resources
.github/
  workflows/            # GitHub Actions deployment workflows
docs/                   # Documentation and analysis notebook
```

## Data Model & Exploratory Analysis

### Star Schema Diagram

![ShopFlow Star Schema](docs/star_schema.png)

### Business Analysis Notebook

The project also includes a notebook for exploratory data analysis, KPI validation, and business queries using the Gold layer.

See [`docs/Analysis_Notebook.ipynb`](docs/Analysis_Notebook.ipynb).

## CI/CD – GitHub Actions

GitHub Actions automates Databricks Asset Bundle deployment based on the branch receiving the push.

| Branch | Workflow | Target |
|---|---|---|
| `dev` | `deploy-bundle-dev.yml` | `dev` |
| `main` | `deploy-bundle-prod.yml` | `prod` |

### Deployment Flow

- A push to `dev` triggers the development deployment workflow.
- A push or merge to `main` triggers the production deployment workflow.
- Each workflow validates and deploys the Databricks Asset Bundle to its configured target.

### Required GitHub Secrets

Configure these secrets under **GitHub → Settings → Secrets and variables → Actions**:

| Secret | Purpose |
|---|---|
| `DATABRICKS_HOST` | Databricks workspace URL |
| `DATABRICKS_TOKEN` | Authentication token |

Use separate GitHub environments for development and production credentials if required.

## Databricks Asset Bundles (DAB)

The project uses Databricks Asset Bundles to define and deploy the pipeline job.

Key configuration files:

- **`databricks.yml`** – Defines the bundle, variables, and deployment targets.
- **`resources/dbt_shopflow_job.yml`** – Defines the Databricks job and its dbt task.

The dbt task is configured to execute the pipeline commands:

```bash
dbt deps
dbt seed
dbt snapshot
dbt run
dbt test
```

The deployed job can be managed and executed through the Databricks Jobs interface.

To deploy locally, configure your Databricks host and token, then run:

```bash
databricks bundle deploy -t dev
```

For production deployment:

```bash
databricks bundle deploy -t prod
```

To run the deployed development job:

```bash
databricks bundle run dbtXdatabricks_shopflow -t dev
```

## Future Improvements

- Integrate production data sources instead of CSV seeds.
- Configure source freshness checks.
- Add automated dbt CI testing for pull requests.
- Extend business dashboards and analytics.

## License

See the [LICENSE](LICENSE) file.
