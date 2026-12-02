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

[The Complete Hands-On Introduction to Apache Airflow](https://www.udemy.com/course/the-complete-hands-on-course-to-master-apache-airflow) by Marc Lamberti on Udemy

[Apache Airflow: Complete Hands-On Beginner to Advanced Class](https://www.udemy.com/course/apache-airflow-course) by Alexandra Abbas on Udemy

[Apache Airflow: Hands-On Course](https://prepare.sh/course/apache-airflow) by Prepare.sh - Build real DAGs, operators, scheduling and task data passing in hands-on tutorials running on a real Airflow environment (free lessons; hands-on tutorials on the paid plan)

[Data Pipelines with Apache Airflow](https://www.manning.com/books/data-pipelines-with-apache-airflow) and [Second Edition](https://www.manning.com/books/data-pipelines-with-apache-airflow-second-edition) Apache Airflow Books on Amazon

&nbsp;

## Airflow as a Service

[Astro](https://www.astronomer.io/product) - Provided by Astronomer, Astro is the modern data orchestration platform, powered by Apache Airflow. Astro enables data engineers, data scientists, and data analysts to build, run, and observe pipelines-as-code.

[Google Cloud Composer](https://cloud.google.com/composer) - Managed Apache Airflow service on Google Cloud Platform

[Amazon Managed Workflows for Apache Airflow](https://aws.amazon.com/managed-workflows-for-apache-airflow) - Managed Apache Airflow on Amazon Web Services (AWS)

[Azure Data Factory Managed Airflow](https://learn.microsoft.com/azure/data-factory/concept-managed-airflow) - Managed Apache Airflow service on Azure

[Yandex Managed Service for Apache Airflow](https://cloud.yandex.com/en/services/managed-airflow) - Managed Apache Airflow on Yandex Cloud

[STACKIT Workflows](https://docs.stackit.cloud/products/data-and-ai/workflows/) - Managed Apache Airflow on STACKIT Cloud

[OptimaFlo](https://optimaflo.io) - Managed Apache Airflow inside your own AWS or GCP account, as part of an AI-operated data platform on Apache Iceberg

&nbsp;

## Airflow Technology Consultancy Support

[Ksolves Apache Airflow Support](https://www.ksolves.com/support-services/apache-airflow) - Airflow Service Provider - Support, Consultation, Migration

[DharmOps Apache Airflow Consulting](https://www.dharmops.com/services/data-platform-engineering/apache-airflow-consulting) - Airflow consulting and support - Airflow 2 to 3 upgrades, MWAA and Cloud Composer migration, DAG and scheduler performance, ongoing support

&nbsp;

## Other deployments methods

[Airflow Heroku Deployment](https://github.com/slyapustin/airflow-on-heroku) - Airflow Heroku Deployment allows creating a demo Airflow instance in just a couple of clicks.

[Self-Managed Airflow via CNDI](https://github.com/polyseam/cndi) - Toolkit for deploying Airflow Kubernetes clusters, with support for AWS, GCP, Azure, VMWare, Bare-Metal, and even multi/hybrid cloud support. See [docs](https://docs.cndi.run) for more details.

[Self-managed Airflow on Amazon EKS](https://github.com/awslabs/data-on-eks/tree/main/schedulers/terraform/self-managed-airflow) - Self-managed Airflow on Amazon EKS provides a guide for deploying self-managed Apache Airflow on [Amazon EKS](https://aws.amazon.com/eks/) with [Terraform](https://www.terraform.io/) using Data on EKS Blueprints with the [Terraform Data add-ons](https://registry.terraform.io/modules/aws-ia/eks-data-addons/aws/latest) module, check out the [Data on EKS Airflow blueprint](https://awslabs.github.io/data-on-eks/docs/blueprints/job-schedulers/self-managed-airflow).

[Amazon MWAA Terraform Module](https://github.com/aws-ia/terraform-aws-mwaa) allows you to deploy Amazon Managed Workflows for Apache Airflow using the official Terraform module. For a full example on how to use Amazon MWAA, check out the [Data on EKS MWAA blueprint](https://awslabs.github.io/data-on-eks/docs/blueprints/job-schedulers/aws-managed-airflow).

[Pre-installed Apache Airflow at HOSTKEY](https://hostkey.com/apps/data-science/apache-airflow/) - Ready-to-use Apache Airflow on rented virtual (VPS) or dedicated servers in Europe, the USA and Turkey.

&nbsp;

## Third Party Airflow Plugins and Providers

[Astronomer Registry](https://registry.astronomer.io/) - The discovery and distribution hub for Apache Airflow integrations created to aggregate and curate the best bits of the ecosystem.

[Airflow Plugins](https://github.com/airflow-plugins/) - Central collection of repositories of various plugins for Airflow, including mailchimp, trello, sftp, GitHub, etc.

[Airflow ECR Plugin](https://github.com/asandeep/airflow-ecr-plugin) - Plugin to refresh AWS ECR login token at regular intervals. This is helpful where DockerOperator needs to pull images hosted on ECR.

[Airflow OpenMLDB Provider](https://github.com/4paradigm/OpenMLDB/tree/main/extensions/airflow-provider-openmldb) - Airflow OpenMLDB Provider containing Operators for Feature Extraction on OpenMLDB.

[Airflow Apache Mesos Provider](https://github.com/AVENTER-UG/airflow-provider-mesos/blob/master/README.md) - Airflow Apache Mesos Provider containing Scheduler to scale out with Apache Mesos.

[Airflow Netezza Provider](https://github.com/sanjay-rendu/apache-airflow-providers-nz) - Airflow Provider to connect with [Netezza](https://www.ibm.com/products/netezza) using [nzpy](https://github.com/IBM/nzpy)

[Airflow Grafana Loki Provider](https://github.com/snjypl/airflow-provider-grafana-loki) - Provides Hook and LogHandler that integrates with [Grafana Loki](https://grafana.com/oss/loki/). This provides a LogHandler for writing and reading Task Logs to and from Grafana Loki.

[Airflow SAS Provider](https://github.com/sassoftware/sas-airflow-provider) - Provides Hook and Operators for creating Airflow tasks to execute [SAS](https://sas.com) Studio Flows and Jobs.

[Airflow Cloudera Provider](https://github.com/cloudera/cloudera-airflow-plugins/tree/main/cloudera_airflow_provider) - Provides Hooks and Operators to interact and run your workloads onto Cloudera Data Platform Services

[Airflow Alembic Provider](https://github.com/astronomer/airflow-provider-alembic) - Provides Hooks and Operators to run Database Migrations with Alembic

[Airflow Pulumi Provider](https://github.com/astronomer/airflow-provider-pulumi) - Provides Hooks and Operators to manage Infrastructure-as-Code with Pulumi

[Airflow DolphinDB Provider](https://github.com/dolphindb/airflow-provider-dolphindb) - Provides Hooks and Operators to run scripts with [DolphinDB](https://www.dolphindb.com).

[Airflow TM1 Provider](https://github.com/airflow-provider-tm1/airflow-provider-tm1) - Provides Hook and Operators to simplify connecting to the IBM Cognos TM1 / Planning Analytics database over REST API.

[Astronomer Cosmos](https://github.com/astronomer/astronomer-cosmos) - Run your dbt Core projects as Apache Airflow DAGs and Task Groups with a few lines of code.

[Airflow OpenTelemetry Provider](https://github.com/howardyoo/airflow_otel_provider) - Provides Hook and EventListener which will generate traces, metrics, and logs in [OpenTelemetry](https://opentelemetry.io/) for your DAG runs.

[Airflow Couchbase Provider](https://github.com/Couchbase-Ecosystem/airflow-providers-couchbase) - Provides Hook to seamlessly interact with Couchbase databases, execute queries, manage documents, and more.

[Airflow SAP HANA Provider](https://github.com/j6takish/airflow-provider-sap-hana) - Provides Hook to interact with SAP HANA. Allows the use of the Airflow SQL Operators and database hook methods, including methods which interact with sqlalchemy.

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

[Airflow rivet Provider](https://github.com/panchenkoai/airflow-provider-rivet) - Provides Operators and DAG builders that run [rivet](https://github.com/panchenkoai/rivet) batch and CDC extracts from PostgreSQL, MySQL, SQL Server, Oracle and MongoDB to S3, GCS, Azure Blob or local disk, and loads into BigQuery, Snowflake and ClickHouse; failures map to Airflow retries with rivet's error code and action.

[Airflow CoworkingView Provider](https://github.com/coworkingview/flex-office-data/tree/main/integrations/airflow) - Provides a Hook and Operator to fetch flexible-office price-index rates for a city from the public [CoworkingView](https://coworkingview.com) API into XCom or a JSON file. Available on [PyPI](https://pypi.org/project/airflow-provider-coworkingview/).

[Airflow TTDU Provider](https://github.com/etacbae6768-a11y/ttdu-integrations/tree/main/airflow-provider-ttdu) - Provides a Hook and an Operator to run [TTDU](https://toolsthatdontupload.com) document flows (receipt photos to PDF, Korean payroll check, personal-data redaction, HWP/HWPX to PDF) from a DAG, either on an offline runner on the same machine (files stay local) or on the TTDU hub API. Results are written to a folder; names, sizes and SHA-256 go to XCom. Supports Airflow 3.x. Available on [PyPI](https://pypi.org/project/airflow-provider-ttdu/).

[Airflow Lexio Rent Provider](https://github.com/lexio-rent-git/airflow-provider-lexio) - Provides a Hook, Operators and a Sensor for the [Lexio Rent](https://lexio.rent/logiciel-location-voiture) car rental management API: export fleet, rentals and customers to a warehouse, and react to rental events from the API's event feed, which has no webhooks.

[Dagwick](https://github.com/dagwick/dagwick) - A read-only Airflow 3 UI plugin and CLI that grades each DAG from A to F against best-practice checks (retries, timeouts, failure alerts, secrets in DAG files and more) and shows how to fix each one. Teams can reweight, turn off or acknowledge any check. Available on [PyPI](https://pypi.org/project/dagwick/).

[gridpin-orchestrators](https://pypi.org/project/gridpin-orchestrators/) - Geocode a column of addresses inside a DAG without a network call: an offline geocoder that reads one file per country.

&nbsp;

## Async Providers

[Astronomer Providers](https://github.com/astronomer/astronomer-providers) - A collection of Async Operators and Sensors for Apache Airflow built and maintained by Astronomer.

&nbsp;

## Third Party Airflow Helm Charts

Apache Airflow releases the [Official Apache Airflow Community Chart](https://airflow.apache.org/docs/helm-chart/stable/index.html) as of early 2021 but historically there were few other popular charts

[User Community Chart](https://github.com/airflow-helm/charts) - the user community managed chart that has existed since 2018 and was previously called [stable/airflow](https://github.com/helm/charts/tree/master/stable/airflow) on the official (now deprecated) Helm Charts repo.

[Bitnami Chart](https://github.com/bitnami/charts/tree/master/bitnami/airflow) - Bitnami manages a number of charts and the Airflow chart is one of those

[Astronomer Chart](https://github.com/astronomer/airflow-chart) - The chart managed by Astronomer Chart. This was the original chart that the Official Airflow Community chart is based on (it was donated by Astronomer)

&nbsp;

## Tools integrating with Airflow

[ADA](https://github.com/IBM/ada) - A microservice created to retrieve analytics metrics from an Airflow database instance.

[as-scraper](https://github.com/Avila-Systems/as-scraper) - An integration with Selenium to build & maintain web scrapers inside Airflow.

[afctl](https://github.com/qubole/afctl) - A CLI tool that includes everything required to create, manage and deploy airflow projects faster and smoother.

[airflint](https://github.com/feluelle/airflint) - Enforce Best Practices for all your Airflow DAGs.

[airflow-aws-executors](https://github.com/aelzeiny/airflow-aws-executors) - Run Airflow Tasks directly on AWS Batch, AWS Fargate, or AWS ECS; provisioning less infra is more.

[airflow-code-editor](https://github.com/andreax79/airflow-code-editor) - A tool for Apache Airflow that allows you to edit DAGs in browser.

[airflow-diagrams](https://github.com/feluelle/airflow-diagrams) - Auto-generated Diagrams from Airflow DAGs

[airflow-maintenance-dags](https://github.com/teamclairvoyant/airflow-maintenance-dags) - [Clairvoyant](https://clairvoyantsoft.com/) has a repo of Airflow DAGs that operator on Airflow itself, clearing out various bits of the backing metadata store.

[airflow-parse-bench](https://github.com/AlvaroCavalcante/airflow-parse-bench) - A Python tool (CLI) to measure and compare the parse time of your DAGs in your local machine.

[AirflowK8sDebugger](https://github.com/Javier162380/AirflowKuberentesDebugger) - A library for generate k8s pod yaml templates from an Airflow dag using the KubernetesPodOperator.

[Airflow Ditto](https://github.com/angadsingh/airflow-ditto) - An extensible framework to do transformations to an Airflow DAG and convert it into another DAG which is flow-isomorphic with the original DAG, to be able to run it on different environments (e.g. on different clouds, or even different container frameworks - Apache Spark on YARN vs Kubernetes). Comes with out-of-the-box support for EMR-to-HDInsight-DAG transforms.

[Amundsen](https://github.com/amundsen-io/amundsen) - Amundsen is a data discovery and metadata platform for improving the productivity of data analysts, data scientists and engineers when interacting with data. It can surface which Airflow task generates a given table.

[Apache-Liminal-Incubating](https://github.com/apache/incubator-liminal) -  Liminal provides a domain-specific-language (DSL) to build ML/AI workflows on top of Apache Airflow. Its goal is to operationalise the machine learning process, allowing data scientists to quickly transition from a successful experiment to an automated pipeline of model training, validation, deployment and inference in production.

[Astro CLI](https://docs.astronomer.io/astro/cli/overview) - The Astro CLI is the easiest way to get a local Airflow server for prototyping and development.

[Astro SDK](https://github.com/astronomer/astro-sdk) - Astro SDK allows rapid and clean development of Extract, Load, Transform workflows using Python and SQL, powered by Apache Airflow and maintained by Astronomer.

[Bilig WorkPaper](https://proompteng.github.io/bilig/airflow-workpaper-dag.html) - Third-party Airflow DAG example for running formula-backed WorkPaper calculations with compact XCom proof and JSON readback verification.

[Chartis](https://github.com/trejas/chartis) - Python package to convert Common Workflow Language (CWL) into Airflow DAG.

[CWL-Airflow](https://github.com/Barski-lab/cwl-airflow) - Python package to extend Apache-Airflow 1.10.11 functionality with CWL v1.2 support.

[DAG Doctor](https://mcp.contentsweep.ai/dag-doctor/demos/exported-incident) - Diagnose supported Airflow task failures from exported DAG source and incident context. A reproducible synthetic example links a finding to the evidence in an exported incident.

[DAGify](https://github.com/GoogleCloudPlatform/dagify) - A Python tool which converts Control-M workflows to Airflow DAGs.

[dag-factory](https://github.com/ajbosco/dag-factory) - A library for dynamically generating Apache Airflow DAGs from YAML configuration files.

[Dag Dependencies viewer](https://github.com/ms32035/airflow-dag-dependencies) - A tool which creates a view to visualize dependencies between the Airflow DAGs

[data-dag](https://github.com/rearc-data/data-dag) - A library for building factories to dynamically generate DAGs from data (such as YAML files)

[Databand](https://databand.ai/) - Observability platform built on top of Airflow.

[DataHub](https://datahubproject.io/) - A metadata platform for the modern data stack. It can automatically [collect lineage and other metadata](https://datahubproject.io/docs/metadata-ingestion#lineage-with-airflow) from Airflow.

[dbt (data build tool)](https://docs.getdbt.com/) - Data transformation tool, [dbt jobs can be scheduled using Airflow](https://docs.getdbt.com/docs/running-a-dbt-project/running-dbt-in-production/#using-airflow).

[Domino](https://github.com/Tauffer-Consulting/domino) - Domino is an open source Graphical User Interface platform for creating data and Machine Learning workflows (DAGs) with no-code, visually intuitive drag-and-drop actions. It is also a standard for publishing and sharing your Python code so it can be automatically used by anyone, directly in the GUI.

[Elyra](https://github.com/elyra-ai/elyra) - Elyra provides a visual editor that enables data scientists to create AI pipelines in a low-code/no-code fashion.

[Flowrs](https://github.com/jvanbuel/flowrs) - Flowrs is a TUI application for Apache Airflow that allows you to monitor, inspect and trigger Airflow DAGs from the comforts of your terminal.

[gusty](https://github.com/chriscardillo/gusty) - Create a DAG using any number of YAML, Python, Jupyter Notebook, or R Markdown files that represent individual tasks in the DAG. gusty also configures dependencies, DAGs, and TaskGroups, features support for your local operators, and more. A fully containerized demo is available [here](https://github.com/chriscardillo/gusty-demo).

[Heimdall](https://github.com/patterninc/heimdall) - A lightweight, pluggable data orchestration and job execution platform (inspired by [Netflix Genie](https://github.com/Netflix/genie)) that abstracts data infrastructure behind a secure, consistent API. Airflow DAGs can submit and monitor jobs across engines like Spark, Snowflake, Trino, Clickhouse, Starrocks, and more without embedding credentials or infrastructure logic in the pipeline.

[Marquez](https://marquezproject.ai) - Marquez is an open source metadata service that maintains data provenance, shows how datasets are consumed and produced and centralizes dataset lifecycle management. Marquez can be used with Apache Airflow as an OpenLineage backend.

[Meltano](https://www.meltano.com/) - Open source, self-hosted, CLI-first, debuggable, and extensible ELT tool that embraces [Singer](https://www.singer.io) for extraction and loading, leverages [dbt](https://www.getdbt.com) for transformation, and [integrates with Airflow for orchestration](https://meltano.com/#orchestration).

[Nexla](https://www.nexla.com/) - Build, transform, and manage data flows to and from databases, APIs, streams, SaaS services, events, and even emails. Use Nexla's Airflow Operator to trigger flows to start in other Operators when your Nexla flow finishes running.

[Oozie to Airflow](https://github.com/GoogleCloudPlatform/oozie-to-airflow) - A tool to easily convert between [Apache Oozie](http://oozie.apache.org/) workflows and Apache Airflow workflows.

[Astronomer Orbiter](https://astronomer.github.io/orbiter/) - A framework and tool to convert workflows from different source systems (e.g. Apache Oozie, Control-M, Autosys, CRON, Dag Factory, Luigi) to an Apache Airflow project.

[OpenLineage](https://openlineage.io) - An open standard for the collection of data lineage, which can be used to trace the path of datasets as they traverse multiple systems including Apache Airflow.

[Panda Patrol](https://github.com/aivanzhang/panda_patrol#-panda-patrol) - Test and profile your data right within your Airflow DAGs. With dashboards and alerts already pre-built.

[PowerBI-Airflow-Plugin](https://github.com/ambika-garg/PowerBI_Airflow_Plugin) - The Airflow plugin for Power BI includes a custom Airflow operator designed to refresh Power BI datasets.

[Provero](https://github.com/provero-org/provero) - Declarative data quality engine. Define checks in YAML that compile to batch SQL, with a built-in Apache Airflow provider.

[Pylint-Airflow](https://github.com/BasPH/pylint-airflow) - A Pylint plugin for static code analysis on Airflow code.

[Redactics](https://www.redactics.com) - A managed appliance (built on Airflow) installed next to your databases that powers a growing collection of data management workflows.

[simple-dag-editor](https://github.com/ohadmata/simple-dag-editor) - Zero configuration Airflow tool that let you manage your DAG files.

[Viewflow](https://github.com/datacamp/viewflow) - An Airflow-based framework that allows data scientists to create data models without writing Airflow code.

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

[mcp-server-apache-airflow](https://github.com/yangkyeongmo/mcp-server-apache-airflow) - [MCP](https://modelcontextprotocol.com) server for Apache Airflow

[Airflow Schedule Insights](https://github.com/ponderedw/airflow-schedule-insights) - Airflow Plugin from [Ponder](https://newsletter.ponder.co) that can predict the next DAG run for both scheduled DAGs and event-driven DAGs, visualizing everything in a beautiful Gantt chart.

[airflow-mcp-ponder](https://github.com/ponderedw/airflow-mcp) - [MCP](https://modelcontextprotocol.com) server for Apache Airflow with safe and unsafe modes, and can predict next DAG runs if the instance has the Airflow Schedule Insights plugin installed.

[Airflow Schedule Heatmap](https://github.com/rahrajlat/airflow-schedule-heatmap) - An Airflow plugin that visualizes DAG schedules as a heatmap to reveal scheduler load patterns and help distribute pipelines more evenly.


&nbsp;

## Airflow Provider System Test Dashboards

[Amazon provider package health dashboard](https://aws-mwaa.github.io/open-source/system-tests/dashboard.html) - Dashboard listing all system tests within the Amazon provider package and their current health status: last execution status (succeeded/failed, average duration, ...).

[Google provider package health dashboard](https://storage.googleapis.com/providers-dashboard-html/dashboard.html) - Dashboard listing all system tests within the Google provider package and their current health status

[LLM Providers health dashboard](https://astronomer.github.io/llm-dags-dashboard) - Dashboard listing all system tests within the LLM provider packages and their current health status: execution status for last 7 runs(succeeded/failed, Execution date).

[Teradata Provider health dashboard](https://teradata.github.io/airflow/) - Dashboard listing status of system tests for Teradata Provider and their current health status for last runs.
