---
title: "ETL/ELT"
linkTitle: "ETL/ELT"
usecasedescription:
    text: "Airflow extracts, transforms, and loads data from many systems, in the right order and on time."
overview:
    what: "Extract data from databases, files, and APIs, clean and transform it, and load it into a warehouse for dashboards and reports."
    why: "A report depends on many steps that have to finish in the right order, and any of them can fail. Airflow runs the steps in order, and can retry the ones that fail. On Airflow 3.3 and later, a retry can reconnect to a Spark job that is still running, instead of starting it again."
weight: 10
logo: "etl.png"
blocktype: use-case
---

<div style="display: flex; justify-content: center; align-items: center;">

# Use Airflow for ETL/ELT pipelines

</div>

Use Airflow for ETL/ELT when data has to be extracted from several systems, transformed, and loaded in the right order, on a schedule or when new data arrives.

Extract-Transform-Load (ETL) and Extract-Load-Transform (ELT) data pipelines are the most common use case for Apache Airflow. In the [2025 Apache Airflow survey](https://airflow.apache.org/survey/), 90% of the respondents who described their use cases use Airflow for ETL/ELT, for analytics, business operations, or both.

</br>

## Why use Airflow for ETL/ELT pipelines?

Airflow is a good fit for ETL/ELT for several reasons:

- **Durability**: Airflow can retry failed tasks, and alert you when a pipeline fails. On Airflow 3.3 and later, a retried task can reconnect to a job that is still running in a system such as Spark or BigQuery, instead of submitting it again.
- **Pipelines run when the data is ready**: When each query runs on its own schedule, it can start before its input has arrived and produce stale results. Airflow can [run a Dag when the data it depends on is updated](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/asset-scheduling.html).
- **Dependencies are clear**: Airflow runs each step only after the steps it depends on have finished, including steps in other Dags.
- **One workflow from source to report**: The same Dag can extract and transform the data, refresh a dashboard, and send out a report.
- **More people can create pipelines**: Dags are Python code, so a data team can generate them from simple definitions in YAML and SQL. Analysts can then add a pipeline without writing a Dag.

</br>

## Data asset pipelines

An Asset represents data that your pipelines produce or use, such as a table, a file, or a machine learning model. You can start with the data you want to produce, and Airflow runs each step when the data it depends on is updated. Use this approach when several pipelines or teams depend on each other's data. Assets were called Datasets before Airflow 3.

- **[Assets defined in Python](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/assets.html)** (Airflow 3.0 and later): Add the `@asset` decorator to a Python function that produces data. Airflow creates the Asset, and a Dag that updates it.
- **[Asset-aware scheduling](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/asset-scheduling.html)**: Run a Dag when the Assets it depends on are updated. A Dag can wait for all of its Assets, or run when any one of them is updated.
- **[Asset partitions](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/assets.html#asset-partitions)** (Airflow 3.2 and later): An Asset can be divided into parts, such as one for each day or region. A Dag can then process only the part that changed, instead of the whole table.
- **[Asset graph](https://airflow.apache.org/docs/apache-airflow/stable/ui.html#asset-graph-view)**: See in the Airflow UI which Dags produce each Asset, and which Dags use it.
- **[Data lineage](https://airflow.apache.org/docs/apache-airflow-providers-openlineage/stable/index.html)**: Airflow can record which data each task reads and writes, using the OpenLineage open standard. When something breaks, a lineage tool can then show you what else is affected.

</br>

## Airflow features for ETL/ELT pipelines

These Airflow features are useful for ETL/ELT:

- **[Durable execution](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/resumable-tasks.html)** (Airflow 3.3 and later): Operators for Spark, Databricks, Snowflake, BigQuery, Redshift, and Glue can save the ID of the job they started, and reconnect to it on a retry. Your own tasks can save their progress too, such as the last file they loaded.
- **[Retry policies](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/tasks.html#retry-policies)** (Airflow 3.3 and later): Set what happens for each kind of error, such as waiting after a rate limit or stopping when credentials have expired. A model can also [read the error and classify it](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/retry_policies.html), and your settings for each category decide what happens next.
- **[Schema comparison](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/operators/llm_schema_compare.html)**: Use a model to compare the schemas of your source and target before loading data. It reports mismatches by severity, so the Dag can stop before incorrect data is loaded.
- **[Object Storage](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/objectstorage.html)**: The Airflow Object Storage is an abstraction over the [Path API](https://docs.python.org/3/library/pathlib.html) that simplifies interaction with object storage systems such as Amazon S3, Google Cloud Storage, and Azure Blob Storage.
- **[dbt projects with Astronomer Cosmos](https://astronomer.github.io/astronomer-cosmos/)**: Cosmos is an open source library that turns a dbt project into an Airflow Dag. You can see, retry, and schedule each dbt model alongside the rest of your pipeline.
- **[Data quality checks](https://airflow.apache.org/docs/apache-airflow-providers-common-sql/stable/operators.html)**: Check a table for missing values, duplicates, or values outside the range you expect. If a check fails, the steps that depend on it don't run, so bad data doesn't reach your reports.
- **[Backfills](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/backfill.html)**: When you fix a pipeline or add a new one, you can run it for past dates. In Airflow 3, you can start a backfill from the UI, the API, or the command line, and limit how many runs happen at once.
- **[Tasks in other languages](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/language-sdks/index.html)** (experimental): Tasks can be written in TypeScript, Go, and Java as well as Python, so you can use code that you already have.
- **[Airflow providers](https://airflow.apache.org/docs/apache-airflow-providers/index.html)**: Airflow providers extend core Airflow functionality with additional modules to simplify integration with popular data tools. You can find a list of active providers [here](https://airflow.apache.org/docs/#active-providers).

</br>

## Example Dags for ETL/ELT pipelines

- **Extract, transform, and load with TaskFlow**: A simple pipeline with one Python function for each step. See the [tutorial](https://airflow.apache.org/docs/apache-airflow/stable/tutorial/taskflow.html) and the [Dag code](https://airflow.apache.org/docs/apache-airflow/stable/_modules/airflow/example_dags/tutorial_taskflow_api.html).
- **Load a CSV file into Postgres**: Download a file, load it into a staging table, then clean the data and upsert it into a target table. The [tutorial](https://airflow.apache.org/docs/apache-airflow/stable/tutorial/pipeline.html) includes the full Dag.
- **Work with files in object storage**: Fetch air quality data from an API, save it to object storage, and analyze it with DuckDB. See the [tutorial](https://airflow.apache.org/docs/apache-airflow/stable/tutorial/objectstorage.html) and the [Dag code](https://airflow.apache.org/docs/apache-airflow/stable/_modules/airflow/example_dags/tutorial_objectstorage.html).
- **Define an Asset with a decorator**: Create Assets from Python functions with `@asset`. See the [Dag code](https://airflow.apache.org/docs/apache-airflow/stable/_modules/airflow/example_dags/example_asset_decorator.html).
- **Schedule on data updates**: Run a Dag when the Assets it depends on have been updated. See the [Dag code](https://airflow.apache.org/docs/apache-airflow/stable/_modules/airflow/example_dags/example_assets.html).

</br>

## Talks from the Airflow community

These Airflow Summit talks show how people use Airflow for ETL/ELT. Read [how the talks are selected](/use-cases/#how-talks-are-selected).

- **[Streamlining Data Pipelines Creation at Stripe with Airflow](https://airflowsummit.org/sessions/2026/streamlining-data-pipelines-creation-at-stripe-with-airflow/)**, Jiayu Yi (Stripe), Airflow Summit 2026. Engineers and analysts define a dataset in YAML or a web page, and the platform creates the Airflow tasks. It also finds the upstream tasks that each dataset depends on. [Slides](https://airflowsummit.org/slides/2026/streamlining-data-pipelines-creation-at-stripe-with-airflow.pdf) | [Video](https://www.youtube.com/watch?v=XICyDvu0OxA)
- **[Healthcare Interoperability Meets Airflow Extensibility](https://airflowsummit.org/sessions/2026/healthcare-interoperability-meets-airflow-extensibility/)**, Wyatt Shapiro (Zivian Health), Airflow Summit 2026. Zivian Health collects data from the electronic health record systems that its customers use. Each system has its own connector, and Dags are generated from a configuration for each customer. [Slides](https://airflowsummit.org/slides/2026/healthcare-interoperability.pdf) | [Video](https://www.youtube.com/watch?v=O3bom_cpCLM)
- **[Automating Business Intelligence with Airflow: A Practical Guide](https://airflowsummit.org/sessions/2025/automating-business-intelligence-with-airflow-a-practical-guide/)**, Chinni Krishna Abburi (Visa), Airflow Summit 2025. This guide shows how to automate data extraction, transformation, dashboard refreshes, and report distribution. It includes alerts and recovery from failures. [Video](https://www.youtube.com/watch?v=8w_LXyRBv1c)
- **[No More Missed Beats: How Airflow Rescued Our Analytics Pipeline](https://airflowsummit.org/sessions/2025/no-more-missed-beats-how-airflow-rescued-our-analytics-pipeline/)**, Pei-Chi (Miko) Chen (Create Music Group), Airflow Summit 2025. The team replaced queries that ran on separate schedules with Dags that run when their upstream data is ready. This removed stale data and cut processing costs. [Video](https://www.youtube.com/watch?v=8sTRCdrGAVo)
- **[Building on Cosmos: Making dbt on Airflow Easy](https://airflowsummit.org/sessions/2024/building-on-cosmos-making-dbt-on-airflow-easy/)**, Lewis Macdonald and Ethan Stone (Balyasny Asset Management), Airflow Summit 2024. Many teams at the firm run their dbt projects on Airflow, including people who had never used Airflow before. Each dbt model runs as its own task. [Video](https://www.youtube.com/watch?v=si6UCKpurmM)
- **[Streamlining a Mortgage ETL Pipeline with Apache Airflow](https://airflowsummit.org/sessions/2024/streamlining-a-mortgage-etl-pipeline-with-apache-airflow/)**, Zhang Zhang and Jenny Gao (Bloomberg), Airflow Summit 2024. Airflow loads about 5 billion data points on 50 million mortgage loans twice a month. It replaced a process that was managed by hand in spreadsheets. [Video](https://www.youtube.com/watch?v=YF5PnSjQZqo)
