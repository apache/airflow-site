---
title: "Ecosystem"
linkTitle: "Ecosystem"
menu:
  main:
    weight: 30
---


# Ecosystem

These resources and services are not maintained, nor endorsed by the Apache Airflow® Community and Apache Airflow project (maintained by the Committers and the Airflow PMC). Use them at your sole discretion. The community does not verify the licences nor validity of those tools, so it's your responsibility to verify them.

If you would you like to be included on this page, please reach out to the [Apache Airflow dev or user mailing list](https://airflow.apache.org/community/) and let us know or simply open a Pull Request to that page.

&nbsp;

## Learning resources

[Apache Airflow YouTube Channel](https://www.youtube.com/channel/UCSXwxpWZQ7XZ1WL3wqevChA) - Official YouTube Channel

[Airflow Summit](https://airflowsummit.org/) - Conference for Apache Airflow developers

[Awesome Apache Airflow](https://github.com/jghoman/awesome-apache-airflow) - Curated list of resources about Apache Airflow

[Astronomer Academy](https://academy.astronomer.io/) - Full courses and certifications available by the Education team at Astronomer

[The Complete Hands-On Introduction to Apache Airflow 3](https://www.udemy.com/course/the-complete-hands-on-course-to-master-apache-airflow) by Marc Lamberti on Udemy

[Apache Airflow: Hands-On Course](https://prepare.sh/course/apache-airflow) by Prepare.sh - Build real DAGs, operators, scheduling and task data passing in hands-on tutorials running on a real Airflow environment (free lessons; hands-on tutorials on the paid plan)

[Data Pipelines with Apache Airflow, Second Edition](https://www.manning.com/books/data-pipelines-with-apache-airflow-second-edition) - Book from Manning, revised for Airflow 3.

&nbsp;

## Airflow as a Service

[Astro](https://www.astronomer.io/product) - Provided by Astronomer, Astro is the modern data orchestration platform, powered by Apache Airflow. Astro enables data engineers, data scientists, and data analysts to build, run, and observe pipelines-as-code.

[Managed Service for Apache Airflow (formerly Cloud Composer)](https://cloud.google.com/products/managed-service-for-apache-airflow) - Managed Apache Airflow service on Google Cloud Platform

[Amazon Managed Workflows for Apache Airflow](https://aws.amazon.com/managed-workflows-for-apache-airflow) - Managed Apache Airflow on Amazon Web Services (AWS)

[Yandex Managed Service for Apache Airflow](https://yandex.cloud/en/services/managed-airflow) - Managed Apache Airflow on Yandex Cloud

[STACKIT Workflows](https://docs.stackit.cloud/products/data-and-ai/workflows/) - Managed Apache Airflow on STACKIT Cloud

[OptimaFlo](https://optimaflo.io) - Managed Apache Airflow inside your own AWS or GCP account, as part of an AI-operated data platform on Apache Iceberg

&nbsp;

## Airflow Technology Consultancy Support

[Ksolves Apache Airflow Support](https://www.ksolves.com/support-services/apache-airflow) - Airflow Service Provider - Support, Consultation, Migration

[DharmOps Apache Airflow Consulting](https://www.dharmops.com/services/data-platform-engineering/apache-airflow-consulting) - Airflow consulting and support - Airflow 2 to 3 upgrades, MWAA and Cloud Composer migration, DAG and scheduler performance, ongoing support

&nbsp;

## Other deployments methods

[Amazon MWAA Terraform Module](https://github.com/aws-ia/terraform-aws-mwaa) allows you to deploy Amazon Managed Workflows for Apache Airflow using the official Terraform module.

[Pre-installed Apache Airflow at HOSTKEY](https://hostkey.com/apps/data-science/apache-airflow/) - Ready-to-use Apache Airflow on rented virtual (VPS) or dedicated servers in Europe, the USA and Turkey.

[Apache Airflow template for Control Plane](https://docs.controlplane.com/template-catalog/templates/airflow) - Runs the official Airflow image with the CeleryExecutor, a Redis broker and a PostgreSQL metadata database.

[Apache Airflow on Runcrate](https://www.runcrate.ai/docs/integrations/airflow) - Runs Apache Airflow on Runcrate GPU instances using Docker Compose or a Python virtualenv, with persistent volumes and ephemeral GPU task execution via the Runcrate CLI and Python SDK.

&nbsp;

## Third Party Airflow Plugins and Providers

[OpiCalc Airflow Provider](https://github.com/jjingofarouk/opicalc-api-examples/tree/main/airflow-provider) - Provides a hook and operators for OpiCalc API health checks and drug reference searches. Available on [PyPI](https://pypi.org/project/opicalc-airflow-provider/).

[Airflow Registry](https://airflow.apache.org/registry/) - The discovery and distribution hub for Apache Airflow integrations created to aggregate and curate the best bits of the ecosystem.

[Airflow Apache Mesos Provider](https://github.com/AVENTER-UG/airflow-provider-mesos/blob/master/README.md) - Airflow Apache Mesos Provider containing Scheduler to scale out with Apache Mesos.

[Airflow Grafana Loki Provider](https://github.com/snjypl/airflow-provider-grafana-loki) - Provides Hook and LogHandler that integrates with [Grafana Loki](https://grafana.com/oss/loki/). This provides a LogHandler for writing and reading Task Logs to and from Grafana Loki.

[Airflow SAS Provider](https://github.com/sassoftware/sas-airflow-provider) - Provides Hook and Operators for creating Airflow tasks to execute [SAS](https://sas.com) Studio Flows and Jobs.

[Airflow Cloudera Provider](https://github.com/cloudera/cloudera-airflow-plugins/tree/main/cloudera_airflow_provider) - Provides Hooks and Operators to interact and run your workloads onto Cloudera Data Platform Services

[Airflow TM1 Provider](https://github.com/airflow-provider-tm1/airflow-provider-tm1) - Provides Hook and Operators to simplify connecting to the IBM Cognos TM1 / Planning Analytics database over REST API.

[Astronomer Cosmos](https://github.com/astronomer/astronomer-cosmos) - Run your dbt Core projects as Apache Airflow DAGs and Task Groups with a few lines of code.

[Airflow Couchbase Provider](https://github.com/Couchbase-Ecosystem/airflow-providers-couchbase) - Provides Hook to seamlessly interact with Couchbase databases, execute queries, manage documents, and more.

[Airflow SAP HANA Provider](https://github.com/jtakish/airflow-provider-sap-hana) - Provides Hook to interact with SAP HANA. Allows the use of the Airflow SQL Operators and database hook methods, including methods which interact with sqlalchemy.

[Airflow Postgres CSV](https://github.com/Redevil10/airflow-postgres-csv) - Airflow operators for bulk PostgreSQL ↔ CSV transfers using PostgreSQL's native `COPY` command. Provides `PostgresToCsvOperator` and `CsvToPostgresOperator` with support for gzip compression, parameterised queries, and SQL file loading. Available on [PyPI](https://pypi.org/project/airflow-postgres-csv/).

[Airflow FXMacroData Provider](https://github.com/fxmacrodata/airflow-provider-fxmacrodata) - Provides a Hook, Operators and a Sensor for official macroeconomic, FX and release-calendar data from [FXMacroData](https://fxmacrodata.com/?utm_source=airflow&utm_medium=referral&utm_campaign=airflow-provider-fxmacrodata&utm_content=ecosystem). The Sensor waits for a named indicator to actually publish rather than for a scheduled time, so a DAG runs on the release itself.

[Airflow LDAP Auth Manager](https://github.com/emredjan/airflow-ldap-auth-manager) - An Auth Manager for Apache Airflow 3.x that authenticates users against LDAP/Active Directory and maps LDAP groups to Airflow roles (admin / editor / viewer).

[Airflow Watcher](https://github.com/ram07eng/airflow-watcher) - An Airflow UI plugin for monitoring DAG failures, SLA misses, task health, scheduling lag, and cross-DAG dependencies. Includes dashboard views, REST API, and multi-channel alerting (Slack, PagerDuty, Email) with StatsD and Prometheus metrics export. Available on [PyPI](https://pypi.org/project/airflow-watcher/).

[Airflow Plugin Watchdog](https://github.com/Redevil10/airflow-plugin-watchdog) - A lightweight, zero-dependency Airflow 3 plugin that monitors DAG and task health by querying the metadata database — detecting runtime anomalies, failure spikes, missed deadlines, stuck tasks, and schedule anomalies. Adds a dashboard and a configuration UI to the Airflow navbar, with email and webhook alerting. Available on [PyPI](https://pypi.org/project/airflow-plugin-watchdog/).

[Airflow Datris Provider](https://github.com/datris/airflow-provider-datris) - Provides a Hook and Operator to trigger [Datris](https://datris.ai) data pipelines (taps) from a DAG, wait for the run to reach a terminal state, stream Datris logs into the task log, and push run metrics as XComs. Airflow orchestrates, Datris executes. Supports Airflow 3.x.

[Airflow DataExpress Provider](https://github.com/riverbed/DataExpress-Airflow-Provider) - Allows Airflow DAGs to orchestrate high-speed data transfers with Riverbed Data Express(https://www.riverbed.com/products/data-express/)

[Airflow Darkmoon Provider](https://github.com/ASCIT31/airflow-provider-darkmoon) - Provides a Hook, Operators and a Sensor to run [Darkmoon](https://github.com/ASCIT31/Dark-Moon) autonomous AI pentest campaigns from a DAG, wait for the run and gate a pipeline on finding severity. Connects to the Dashboard API of a self-hosted Darkmoon Pro deployment (the Darkmoon engine and CLI are open source, GPL-3.0).

[Airflow Anakin Provider](https://github.com/Anakin-Inc/airflow-provider-anakin) - Provides a Hook and Operators for web data extraction with [Anakin](https://anakin.io): scrape pages to Markdown or structured JSON, crawl and map sites, run web search and browser tasks, and monitor pages for changes from a DAG. Results are pushed as XComs. Supports Airflow 2.10+ and 3.x. Available on [PyPI](https://pypi.org/project/airflow-provider-anakin/).

[Airflow Inbound Webhooks Provider](https://github.com/dheerajturaga/airflow-provider-inbound-webhooks) - Adds an endpoint to the Airflow API server that verifies incoming webhooks and turns each delivery into an asset event that Dags can schedule on, with no relay service or polling sensors. GitHub, GitLab and Jira are built in, and any service that signs with HMAC-SHA256 or sends a secret header works through a connection. Supports Airflow 3.1.1+. Available on [PyPI](https://pypi.org/project/airflow-provider-inbound-webhooks/).

[Airflow rivet Provider](https://github.com/rivet-lab/airflow-provider-rivet) - Provides Operators and DAG builders that run [rivet](https://github.com/rivet-lab/rivet) batch and CDC extracts from PostgreSQL, MySQL, SQL Server, Oracle and MongoDB to S3, GCS, Azure Blob or local disk, and loads into BigQuery, Snowflake and ClickHouse; failures map to Airflow retries with rivet's error code and action.

[Airflow CoworkingView Provider](https://github.com/coworkingview/flex-office-data/tree/main/integrations/airflow) - Provides a Hook and Operator to fetch flexible-office price-index rates for a city from the public [CoworkingView](https://coworkingview.com) API into XCom or a JSON file. Available on [PyPI](https://pypi.org/project/airflow-provider-coworkingview/).

[Airflow TTDU Provider](https://github.com/etacbae6768-a11y/ttdu-integrations/tree/main/airflow-provider-ttdu) - Provides a Hook and an Operator to run [TTDU](https://toolsthatdontupload.com) document flows (receipt photos to PDF, Korean payroll check, personal-data redaction, HWP/HWPX to PDF) from a DAG, either on an offline runner on the same machine (files stay local) or on the TTDU hub API. Results are written to a folder; names, sizes and SHA-256 go to XCom. Supports Airflow 3.x. Available on [PyPI](https://pypi.org/project/airflow-provider-ttdu/).

[Airflow Lexio Rent Provider](https://github.com/lexio-rent-git/airflow-provider-lexio) - Provides a Hook, Operators and a Sensor for the [Lexio Rent](https://lexio.rent/logiciel-location-voiture) car rental management API: export fleet, rentals and customers to a warehouse, and react to rental events from the API's event feed, which has no webhooks.

[Dagwick](https://github.com/dagwick/dagwick) - A read-only Airflow 3 UI plugin and CLI that grades each DAG from A to F against best-practice checks (retries, timeouts, failure alerts, secrets in DAG files and more) and shows how to fix each one. Teams can reweight, turn off or acknowledge any check. Available on [PyPI](https://pypi.org/project/dagwick/).

[gridpin-orchestrators](https://pypi.org/project/gridpin-orchestrators/) - Geocode a column of addresses inside a DAG without a network call: an offline geocoder that reads one file per country.

[Airflow FoxAPIs Provider](https://github.com/OsakaSaul/airflow-provider-foxapis) - Provides a Hook and an Operator to read new private raise filings (SEC Form D) and US layoff records from the [FoxAPIs](https://foxapis.com) API in a DAG; each row links to its source.

[Airflow cPanel Deploy Provider](https://github.com/arabyhost/airflow-provider-cpanel-deploy) - Provides a Hook (`CpanelHook`) with a `cpanel` connection type and an Operator (`CpanelDeployOperator`) to publish a folder, such as a report or a product feed, from a DAG to any cPanel hosting account with an API token, without SSH or FTP. Supports Airflow 2.10+ and 3.x. [Guide with a daily report example](https://arabyhost.com/en/guides/publish-airflow-reports/).

[Airflow Nodecode Provider](https://github.com/nodecode-ai/airflow-provider-nodecode) - Provides a Hook (`NodecodeHook`) and Operators to run [Nodecode](https://nodecode.ai/) [Cyber v1](https://nodecode.ai/cyber) completions, read-only security audits with severity gates, and model discovery in Airflow DAGs. Supports Airflow 2.10+ and 3.x. Available on [PyPI](https://pypi.org/project/airflow-provider-nodecode/).

[Airflow Imagera Provider](https://github.com/alexadams6ix/airflow-provider-imagera) - Provides a Hook (`ImageraHook`) with an `imagera` connection type, an Operator (`ImageraRunOperator`, also deferrable) and a Sensor (`ImageraRunSensor`) to make images, videos, audio and 3D models through [Imagera](https://imagera.ai/). A retried task finds the run it had started and is not charged twice, and a run above your price limit is never started. Supports Airflow 2.10+ and 3.x. Available on [PyPI](https://pypi.org/project/airflow-provider-imagera/).

&nbsp;

[Airflow Giky API Media Review Provider](https://github.com/shisan12323/giky-api-airflow-media-review) - Provides a Hook and a rescheduling Sensor for existing [Giky API](https://gikyapi.com/) image and video tasks. Passes the task ID, state, and review decision through XCom. Supports Airflow 3.4.

[Airflow Paymos Provider](https://github.com/Paymos-labs/airflow-provider-paymos) - Provides a Hook (`PaymosHook`), Operators (`PaymosCreateInvoiceOperator`, `PaymosGetInvoiceOperator`, `PaymosCancelInvoiceOperator`, `PaymosCreateRefundOperator`, `PaymosGetBalancesOperator`, `PaymosCreateWithdrawalOperator`), and a Sensor (`PaymosInvoiceStatusSensor`) for the [Paymos](https://paymos.io) custodial crypto payment processor: create and track stablecoin (USDT, USDC, USD1, DAI) and tokenized gold (XAUT) invoices, monitor settlement status, inspect balances, and dispatch withdrawals from a DAG. Supports Airflow 2.9+ and 3.x. Available on [PyPI](https://pypi.org/project/airflow-provider-paymos/).

[Airflow Tensorust Provider](https://github.com/Mattbusel/tensorust-py) - Provides a Hook (`TensorustHook`), a `tensorust` connection type and Operators (`TensorustScreenOperator`, `TensorustLLMPriceOperator`) to screen vendor and customer lists against US restricted-party lists (DoD 1260H, Section 889, FCC Covered List, UFLPA, BIOSECURE, OFAC SDN and Consolidated) with an optional fail-on-hit gate, and to read current LLM API prices from [Tensorust](https://tensorust.com). Supports Airflow 2.9+ and 3.x. Available on [PyPI](https://pypi.org/project/tensorust/) as `tensorust[airflow]`.

[Airflow Proxmint Provider](https://github.com/proxmint/airflow-provider-proxmint) - Provides a Hook (`ProxmintHook`), an Operator (`ProxmintFetchOperator`) and a `proxmint` connection type to send a DAG's HTTP requests through [Proxmint](https://proxmint.com) residential, datacenter and mobile proxies, with country and city targeting and one exit IP per DAG run. Supports Airflow 2.10+ and 3.x. Available on [PyPI](https://pypi.org/project/airflow-provider-proxmint/).

[Airflow UniRate Provider](https://github.com/UniRate-API/airflow-provider-unirate) - Provides a Hook (`UniRateHook`) with a `unirate` connection type, Operators (`UniRateGetRateOperator`, `UniRateConvertOperator`) and a Sensor (`UniRateRateChangeSensor`) to fetch current currency exchange rates, convert amounts inside a DAG, and wait for a rate to move past a threshold, using the [UniRate API](https://unirateapi.com). Supports Airflow 2.10+ and 3.x. Available on [PyPI](https://pypi.org/project/airflow-provider-unirate/).

[Airflow Grades.com Provider](https://github.com/smart-sites/airflow-provider-grades) - Provides a Hook (`GradesHook`) with a `grades` connection type, Operators (`GradesReviewsOperator`, `GradesReviewSummaryOperator`, `GradesSendReviewRequestOperator`) and a Sensor (`GradesNewReviewSensor`) to read a business's reviews from Google and other review sites, get review totals for a period, wait for new reviews or reviews that need a reply, and send review request emails with [Grades.com](https://www.grades.com). Supports Airflow 2.9+ and 3.x.

[Airflow ArabyBot Provider](https://github.com/arabybot/airflow-provider-arabybot) - Provides a Hook (`ArabyBotHook`) with an `arabybot` connection type, Operators (`WhatsAppTemplateOperator`, `WhatsAppTextOperator`) and a Notifier (`WhatsAppNotifier`) to send WhatsApp messages from a DAG, or when one fails, over the official WhatsApp Business API through [ArabyBot](https://arabybot.com/integrations/airflow?lang=en). A retried task does not send its message twice. Supports Airflow 2.10+ and 3.x.

[Airflow Skip The Rest Provider](https://github.com/LaunchYay/airflow-provider-skip-the-rest) - Provides a Hook (`SkipTheRestHook`), an Operator (`SoftwareCostOperator`) and a Sensor (`SoftwarePriceSensor`) to read what online software costs for a number of people, each price with the vendor's own page and the day it was last seen there, and to wait until a price moves, using the free [Skip The Rest API](https://skiptherest.com/api). No key or connection needed. Supports Airflow 2.10+ and 3.x.

[Airflow Automatio Provider](https://github.com/automatio-co/airflow-provider-automatio) - Provides a Hook (`AutomatioHook`) with an `automatio` connection type and Operators (`AutomatioRunTaskOperator`, `AutomatioSearchWebOperator`, `AutomatioReadPageOperator`, `AutomatioScreenshotOperator`) to give the [Automatio](https://automatio.ai) agent a goal and wait for the result, search the web, read a page as Markdown and take a screenshot. The task operator can defer to the triggerer while it waits. Supports Airflow 2.10+ and 3.x.

[Airflow exchangerates.dev Provider](https://github.com/lavrox/exchangerates-integration-airflow) - Provides a Hook (`ExchangeratesDevHook`) with an `exchangerates_dev` connection type, Operators (`ExchangeratesDevRatesOperator`, `ExchangeratesDevTimeSeriesOperator`, `ExchangeratesDevConvertOperator`) and a Sensor (`ExchangeratesDevRateSensor`) to fetch latest and historical currency exchange rates, get daily rates for a date range, convert amounts inside a DAG, and wait for a rate to pass a level, using the [exchangerates.dev](https://exchangerates.dev) API. Supports Airflow 2.10+ and 3.x. Available on [PyPI](https://pypi.org/project/airflow-provider-exchangerates-dev/).

[Airflow Storage Protect Provider](https://github.com/andrastoth1980/storage-protect-airflow-provider) - Provides a Hook (`StorageProtectHook`), read-only Operators and Sensors to query, monitor and audit IBM Storage Protect (formerly Spectrum Protect / TSM) servers through the Operations Center REST API or the Linux `dsmadmc` CLI. Independent third-party project, not affiliated with or endorsed by The Apache Software Foundation or IBM. Supports Airflow 2.11 and 3.x. Available on [PyPI](https://pypi.org/project/storage-protect-airflow-provider/).

## Third Party Airflow Helm Charts

Apache Airflow releases the [Official Apache Airflow Community Chart](https://airflow.apache.org/docs/helm-chart/stable/index.html) as of early 2021 but historically there were few other popular charts

[Astronomer Chart](https://github.com/astronomer/airflow-chart) - The chart managed by Astronomer Chart. This was the original chart that the Official Airflow Community chart is based on (it was donated by Astronomer)

&nbsp;

## Tools integrating with Airflow

[ADA](https://github.com/IBM/ada) - A microservice created to retrieve analytics metrics from an Airflow database instance.

[as-scraper-airflow](https://github.com/Avila-Systems/as-scraper-airflow) - An integration with Selenium to build & maintain web scrapers inside Airflow.

[airflint](https://github.com/feluelle/airflint) - Enforce Best Practices for all your Airflow DAGs.

[airflow-code-editor](https://github.com/andreax79/airflow-code-editor) - A tool for Apache Airflow that allows you to edit DAGs in browser.

[airflow-diagrams](https://github.com/feluelle/airflow-diagrams) - Auto-generated Diagrams from Airflow DAGs

[airflow-parse-bench](https://github.com/AlvaroCavalcante/airflow-parse-bench) - A Python tool (CLI) to measure and compare the parse time of your DAGs in your local machine.

[Astro CLI](https://www.astronomer.io/docs/astro/cli/overview) - The Astro CLI is the easiest way to get a local Airflow server for prototyping and development.

[DAGify](https://github.com/GoogleCloudPlatform/dagify) - A Python tool which converts Control-M workflows to Airflow DAGs.

[dag-factory](https://github.com/astronomer/dag-factory) - A library for dynamically generating Apache Airflow DAGs from YAML configuration files.

[DataHub](https://datahub.com/) - A metadata platform for the modern data stack. It can automatically [collect lineage and other metadata](https://docs.datahub.com/docs/lineage/airflow) from Airflow.

[dbt (data build tool)](https://docs.getdbt.com/) - Data transformation tool, [dbt jobs can be scheduled using Airflow](https://docs.getdbt.com/docs/deploy/deployment-tools).

[Domino](https://github.com/Tauffer-Consulting/domino) - Domino is an open source Graphical User Interface platform for creating data and Machine Learning workflows (DAGs) with no-code, visually intuitive drag-and-drop actions. It is also a standard for publishing and sharing your Python code so it can be automatically used by anyone, directly in the GUI.

[Elyra](https://github.com/elyra-ai/elyra) - Elyra provides a visual editor that enables data scientists to create AI pipelines in a low-code/no-code fashion.

[Flowrs](https://github.com/jvanbuel/flowrs) - Flowrs is a TUI application for Apache Airflow that allows you to monitor, inspect and trigger Airflow DAGs from the comforts of your terminal.

[gusty](https://github.com/pipeline-tools/gusty) - Create a DAG using any number of YAML, Python, Jupyter Notebook, or R Markdown files that represent individual tasks in the DAG. gusty also configures dependencies, DAGs, and TaskGroups, features support for your local operators, and more.

[Heimdall](https://github.com/patterninc/heimdall) - A lightweight, pluggable data orchestration and job execution platform (inspired by [Netflix Genie](https://github.com/Netflix/genie)) that abstracts data infrastructure behind a secure, consistent API. Airflow DAGs can submit and monitor jobs across engines like Spark, Snowflake, Trino, Clickhouse, Starrocks, and more without embedding credentials or infrastructure logic in the pipeline.

[Kovallent](https://github.com/kovallent/kovallent) - A coding agent can audit Airflow DAG code through Kovallent's local MCP server, kov mcp, which checks it against a contract file in the repo for missing required parameters, hardcoded credentials and infrastructure pinned to one environment. No tool lets the agent declare a check passed; kov mcp is not a sandbox, and only CI is a gate.

[Marquez](https://marquezproject.ai) - Marquez is an open source metadata service that maintains data provenance, shows how datasets are consumed and produced and centralizes dataset lifecycle management. Marquez can be used with Apache Airflow as an OpenLineage backend.

[Meltano](https://www.meltano.com/) - Open source, self-hosted, CLI-first, debuggable, and extensible ELT tool that embraces [Singer](https://www.singer.io) for extraction and loading, leverages [dbt](https://www.getdbt.com) for transformation, and [integrates with Airflow for orchestration](https://docs.meltano.com/guide/orchestration).

[Nexla](https://www.nexla.com/) - Build, transform, and manage data flows to and from databases, APIs, streams, SaaS services, events, and even emails. Use Nexla's Airflow Operator to trigger flows to start in other Operators when your Nexla flow finishes running.

[OLake Go](https://olake.io/) - Open-source EL (Extract-Load) platform that writes Apache Iceberg tables or Parquet files to object storage. [Run OLake Go Sync on Kubernetes Using Apache Airflow](https://olake.io/blog/olake-airflow/).

[Oozie to Airflow](https://github.com/GoogleCloudPlatform/oozie-to-airflow) - A tool to easily convert between [Apache Oozie](https://attic.apache.org/projects/oozie.html) workflows and Apache Airflow workflows.

[OpenLineage](https://openlineage.io) - An open standard for the collection of data lineage, which can be used to trace the path of datasets as they traverse multiple systems including Apache Airflow.

[Panda Patrol](https://github.com/aivanzhang/panda_patrol#-panda-patrol) - Test and profile your data right within your Airflow DAGs. With dashboards and alerts already pre-built.

[PowerBI-Airflow-Plugin](https://github.com/ambika-garg/PowerBI_Airflow_Plugin) - The Airflow plugin for Power BI includes a custom Airflow operator designed to refresh Power BI datasets.

[Provero](https://github.com/provero-org/provero) - Declarative data quality engine. Define checks in YAML that compile to batch SQL, with a built-in Apache Airflow provider.


[whirl](https://github.com/godatadriven/whirl) - Fast iterative local development and testing of Apache Airflow workflows.

[ZenML](https://github.com/zenml-io/zenml) - Run your machine learning specific pipelines on Airflow, easily integrating with your existing data science tools and workflows.

[Airflow Vscode Extension](https://github.com/necatiarslan/airflow-vscode-extension) This is a VSCode extension for Apache Airflow 2+. You can trigger your DAGs, pause/unpause DAGs, view execution logs, explore source code and do much more.

[Airflow Provider Template](https://github.com/angreal/airflow-provider) - Template and commands for creating and testing airflow provider packages.

[Airflow Template](https://github.com/angreal/airflow) - Template and commands for creating minimal airflow environments for rapid testing and prototyping.

[airflow-pydantic](https://github.com/airflow-laminar/airflow-pydantic) -  [Pydantic](https://pydantic.dev) models for Apache Airflow

[airflow-config](https://github.com/airflow-laminar/airflow-config) - [Pydantic](https://pydantic.dev) / [Hydra](https://hydra.cc) based configuration system for DAG and Task arguments

[airflow-priority](https://github.com/airflow-laminar/airflow-priority) - Priority Tags (P1, P2, etc.) for Airflow DAGs with automated alerting to Datadog, New Relic, Slack, Discord, and more

[airflow-ha](https://github.com/airflow-laminar/airflow-ha) - High Availability (HA) DAG Utility

[airflow-supervisor](https://github.com/airflow-laminar/airflow-supervisor) - Easy-to-use [supervisor](http://supervisord.org) integration for long-running or "always on" DAGs

[airflow-balancer](https://github.com/airflow-laminar/airflow-balancer) - Utilities for tracking hosts and ports and load balancing DAGs

[mcp-server-apache-airflow](https://github.com/yangkyeongmo/mcp-server-apache-airflow) - [MCP](https://modelcontextprotocol.io) server for Apache Airflow

[Airflow Schedule Insights](https://github.com/ponderedw/airflow-schedule-insights) - Airflow Plugin from [Ponder](https://newsletter.ponder.co) that can predict the next DAG run for both scheduled DAGs and event-driven DAGs, visualizing everything in a beautiful Gantt chart.

[airflow-mcp-ponder](https://github.com/ponderedw/airflow-mcp) - [MCP](https://modelcontextprotocol.io) server for Apache Airflow with safe and unsafe modes, and can predict next DAG runs if the instance has the Airflow Schedule Insights plugin installed.

[Airflow Schedule Heatmap](https://github.com/rahrajlat/airflow-schedule-heatmap) - An Airflow plugin that visualizes DAG schedules as a heatmap to reveal scheduler load patterns and help distribute pipelines more evenly.


&nbsp;

## Airflow Provider System Test Dashboards

[Hugging Face provider package health dashboard](https://apache-airflow-huggingface.github.io/hf-airflow-system-tests/) - Dashboard listing all system tests within the Hugging Face provider package listing the provider's system tests and their current health status.

[Amazon provider package health dashboard](https://aws-mwaa.github.io/open-source/system-tests/dashboard.html) - Dashboard listing all system tests within the Amazon provider package and their current health status: last execution status (succeeded/failed, average duration, ...).

[Google provider package health dashboard](https://storage.googleapis.com/providers-dashboard-html/dashboard.html) - Dashboard listing all system tests within the Google provider package and their current health status

[Teradata Provider health dashboard](https://teradata.github.io/airflow/) - Dashboard listing status of system tests for Teradata Provider and their current health status for last runs.
