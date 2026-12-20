# CareSync | From healthcare data to reporting tables

**Personal data engineering project · Azure Data Factory · Azure Databricks · Azure SQL**

Hospital, patient, lab, and insurance data start in different places. CareSync brings them together and turns them into tables people can use for reporting.

```mermaid
flowchart LR
    PG["PostgreSQL"] --> ADF["Azure Data Factory"]
    CSV["CSV files"] --> ADF
    ADF --> L["Landing: collect each batch"]
    L --> B["Bronze: keep raw data"]
    B --> S["Silver: organize records"]
    S --> G["Gold: prepare reporting tables"]
    ADF -. "Log runs" .-> LOG["Azure SQL"]
    classDef source fill:#eaf2ff,stroke:#527db8,color:#102548;
    classDef stage fill:#e0f6f3,stroke:#267d74,color:#0d3834;
    classDef gold fill:#fff0d6,stroke:#aa701b,color:#452903;
    class PG,CSV source;
    class ADF,L,B,S,LOG stage;
    class G gold;
```

**Read the diagram left to right.** Bronze keeps the original records. Silver organizes them and applies changes. Gold prepares the tables people use to answer questions.

## What I built

- **One master pipeline.** It starts the PostgreSQL and CSV loads in parallel, then starts Gold after both finish.
- **Reusable ingestion.** A control table tells the pipeline which tables to load and how to load them.
- **Run tracking.** A shared run ID links the status and row counts for the same execution.

## Explore the code

| Where to look | What it contains |
| --- | --- |
| [Pipelines](./pipeline) | The master pipeline and ingestion steps |
| [Datasets](./dataset) | What the pipelines read and write |
| [Linked services](./linkedService) | Connections to the services the pipeline uses |
| [Databricks notebooks](https://github.com/shivaop/HealthCare-ADB-repo) | The transformations behind Bronze, Silver, and Gold |

## What I verified

A published ADF run completed both source loads and the Gold step. That proves the orchestration ran. A zero-row patient run did not verify a new insert or update. Email notifications are outside the current scope.

Use sample data and your own Azure resources when reproducing this project. Keep credentials and real patient records out of GitHub.
