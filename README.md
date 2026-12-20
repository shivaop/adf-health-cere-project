# CareSync | Azure Data Factory

Azure Data Factory orchestration for the CareSync healthcare data engineering project. This repo contains pipeline, dataset, and linked-service definitions; the transformation notebooks are in the companion [CareSync Databricks repo](https://github.com/shivaop/HealthCare-ADB-repo).

## Data flow

1. `PL_MASTER` starts PostgreSQL and ADLS CSV ingestion in parallel.
2. 2. Source-to-Silver pipelines use Azure SQL control metadata, execute Databricks notebooks, and log results under the master run ID.
   3. 3. `PL_Silver_To_Gold` starts after both source branches finish and builds analytics tables in Databricks.
      4.
      5. ## Repository map
      6.
      7. | Path | Purpose |
      8. | --- | --- |
      9. | `pipeline/` | Master orchestration and ingestion/transformation pipelines |
      10. | `dataset/` | Dataset definitions used by pipeline activities |
      11. | `linkedService/` | Linked-service configuration definitions |
      12. | `publish_config.json` | ADF publish configuration |
      13.
      14. ## Deployment and validation
      15.
      16. A GitHub commit stores source definitions; it does not, by itself, publish them to the live factory. Verify deployment in ADF Monitor under **Triggered** and inspect the source and Gold activities. A published master run has succeeded through Gold; that is not a claim that every later commit was deployed. Email notifications are intentionally outside this project's current scope.
      17.
      18. For reuse, configure connections, permissions, and environment-specific settings in your own Azure resources. Do not commit credentials, access tokens, or real patient data. Preserve notebook paths used by ADF unless you update the references together.
      19.
      20. Based on DataBeli's [CareSync Azure project tutorial](https://www.youtube.com/watch?v=MFK7M9RS85I).
      21. ta Factory

Azure Data Factory orchestration for the CareSync healthcare data engineering project. This repo contains pipeline, dataset, and linked-service definitions; the transformation notebooks are in the companion [CareSync Databricks repo](https://github.com/shivaop/HealthCare-ADB-repo).

## Data flow

1. `PL_MASTER` starts PostgreSQL and ADLS CSV ingestion in parallel.
2. Source-to-Silver pipelines use Azure SQL control metadata, execute Databricks notebooks, and log results under the master run ID.
3. `PL_Silver_To_Gold` starts after both source branches finish and builds analytics tables in Databricks.

## Repository map

| Path | Purpose |
| --- | --- |
| `pipeline/` | Master orchestration and ingestion/transformation pipelines |
| `dataset/` | Dataset definitions used by pipeline activities |
| `linkedService/` | Linked-service configuration definitions |
| `publish_config.json` | ADF publish configuration |

## Deployment and validation

A GitHub commit stores source definitions; it does not, by itself, publish them to the live factory. Verify deployment in ADF Monitor under **Triggered** and inspect the source and Gold activities. A published master run has succeeded through Gold; that is not a claim that every later commit was deployed. Email notifications are intentionally outside this project's current scope.

For reuse, configure connections, permissions, and environment-specific settings in your own Azure resources. Do not commit credentials, access tokens, or real patient data. Preserve notebook paths used by ADF unless you update the references together.

Based on DataBeli's [CareSync Azure project tutorial](https://www.youtube.com/watch?v=MFK7M9RS85I).
