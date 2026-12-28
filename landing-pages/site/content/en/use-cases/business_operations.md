---
title: "Business Operations"
linkTitle: "Business Operations"
usecasedescription:
    text: "Companies use Airflow to run business operations that are built on data, such as dynamic pricing, supply chain management, or marketing automation."
overview:
    what: "Run the everyday work of a business, such as triaging support tickets, sending customer reports, and updating recommendations."
    why: "This work spans many systems, and customers notice when it is late. Airflow connects those systems in one workflow, and shows you what ran, what failed, and why."
weight: 20
logo: "business-ops.png"
blocktype: use-case
---

<div style="display: flex; justify-content: center; align-items: center;">

# Use Airflow for Business Operations

</div>

Use Airflow for business operations when everyday work, such as reports, approvals, and updates to customer data, spans several systems and has to run reliably.

For many companies, Airflow delivers the data that powers their core business applications. For example, Airflow can aggregate user data for personalized recommendations, update the analytics in a user-facing dashboard, or prepare the input data for an LLM.

</br>

## Why use Airflow for Business Operations?

Airflow is a good fit for business operations for several reasons:

- **One place for different kinds of work**: The same Airflow deployment can update internal records, refresh dashboards, and publish data for customers or the public.
- **People can use it from their own tools**: A Dag can be started from another application and send its results back there. People who have never used Airflow can start a workflow and see the outcome.
- **Changes can be checked first**: A Dag can validate a change to a business rule before it takes effect, and Airflow keeps a record of each run.
- **The work adjusts to the request**: Airflow can [create tasks at runtime](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/dynamic-task-mapping.html), so a workflow can run as many checks or reports as each request needs.
- **Work is delivered on time**: Airflow runs work on a schedule, and can retry failed tasks and notify you when something goes wrong.

</br>

## Airflow features for Business Operations

These Airflow features are useful for business operations:

- [**Dynamic task mapping**](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/dynamic-task-mapping.html): Create one task for each customer or report at runtime, so the pipeline adjusts as those lists change.
- [**Assets**](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/asset-scheduling.html): Run a pipeline when the data it needs is ready, instead of at a fixed time. Each team can then manage the pipelines for its own data, and other teams can build on that data. Assets were called Datasets before Airflow 3.
- [**Dag versioning**](https://airflow.apache.org/docs/apache-airflow/stable/administration-and-deployment/dag-bundles.html) (Airflow 3.0 and later): When a business process changes, you can still see what the Dag looked like for earlier runs. Dags loaded from Git also use the same version of the code for the whole run.
- [**Human-in-the-Loop**](https://airflow.apache.org/docs/apache-airflow/stable/tutorial/hitl.html) (Airflow 3.1 and later): Pause a run until a person approves a step or chooses what happens next, for example before a refund is sent or a price is changed.
- [**Notifications**](https://airflow.apache.org/docs/apache-airflow-providers/core-extensions/notifications.html): Send an alert to the tools your team uses, such as Slack or email, when something goes wrong.

</br>

## Example Dags for Business Operations

- **Triage support tickets**: A model reads each ticket and returns its priority, category, and a suggested next action, with one task per ticket. See the [walkthrough](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/use_cases/triage_support_tickets.html) and the [Dag code](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/_modules/airflow/providers/common/ai/example_dags/example_llm_analysis_pipeline.html).
- **Send a monthly report**: Download a CSV file every month, have a model write the SQL that answers a fixed question, and email the results. See the [walkthrough](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/use_cases/monthly_report_from_a_csv.html) and the [Dag code](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/_modules/airflow/providers/common/ai/example_dags/example_llm_survey_analysis.html).
- **Create one task per item at runtime**: The pattern behind one task per customer or report. See the [Dag code](https://airflow.apache.org/docs/apache-airflow/stable/_modules/airflow/example_dags/example_dynamic_task_mapping.html).

</br>

## Talks from the Airflow community

These Airflow Summit talks show how people use Airflow for business operations. Read [how the talks are selected](/use-cases/#how-talks-are-selected).

- **[Self-Service DAGs: Event-Driven Design for GitHub Actions and Airflow at Lyft](https://airflowsummit.org/sessions/2026/self-service-dags-event-driven-design-for-github-actions-and-airflow-at-lyft/)**, Ken Obata (Lyft), Airflow Summit 2026. Ken Obata builds a data platform that supports dynamic ride pricing at Lyft. Analysts and scientists set the rules for how much drivers are paid, and those rules are kept in GitHub. When someone proposes a change, Airflow runs the checks it needs and shows the results in GitHub. The change can't be merged until the checks pass, and no data engineer has to be involved. [Slides](https://airflowsummit.org/slides/2026/self-service-dags-event.pdf) | [Video](https://www.youtube.com/watch?v=F_08XtMlmm4)
- **[How Airflow Runs The Weather](https://airflowsummit.org/sessions/2025/how-airflow-runs-the-weather/)**, Eloi Codina Torras (Meteosim), Airflow Summit 2025. Meteosim runs more than 600 weather and air quality simulations every day on a computing cluster. Its customers use them to plan operations and respond to emergencies. [Slides](https://airflowsummit.org/slides/2025/how-airflow-runs-the-weather.pdf) | [Video](https://www.youtube.com/watch?v=B0_kdNYQpiU)
- **[Learn from Deutsche Bank: Using Apache Airflow in Regulated Environments](https://airflowsummit.org/sessions/2025/learn-from-deutsche-bank-using-apache-airflow-in-regulated-environments/)**, Christian Foernges (Deutsche Bank), Airflow Summit 2025. Deutsche Bank's Corporate Bank operates in more than 35 countries, each with its own rules for storing and accessing data. It uses Airflow for regulatory reporting and data processing, both on premises and in the cloud. [Video](https://www.youtube.com/watch?v=Pzbin55GJgU)
- **[Pittsburgh Goes With The Flow - Use Cases In Local Government](https://airflowsummit.org/sessions/2025/pittsburgh-goes-with-the-flow-use-cases-in-local-government/)**, Alida Laney (City of Pittsburgh), Airflow Summit 2025. The City of Pittsburgh uses Airflow for everyday work, such as balancing employee time banks, updating internal dashboards, and publishing data for the public. [Video](https://www.youtube.com/watch?v=lCGjH2YLG-4)
- **[Optimizing Critical Operations: Enhancing Robinhood's Workflow Journey with Airflow](https://airflowsummit.org/sessions/2024/optimizing-critical-operations-enhancing-robinhood-s-workflow-journey-with-airflow/)**, Kevin Wang, Palanieppan Muthiah, and Peiqiu Tian (Robinhood), Airflow Summit 2024. Robinhood uses Airflow for the daily work of a brokerage, such as margin management, trade settlement, money movement, and regulatory reports. [Slides](https://airflowsummit.org/slides/2024/34-Optimizing-Critical-Operations.pdf) | [Video](https://www.youtube.com/watch?v=0-_m1CTKE1I)
