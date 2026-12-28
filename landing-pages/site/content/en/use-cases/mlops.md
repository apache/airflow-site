---
title: "MLOps"
linkTitle: "MLOps"
usecasedescription:
    text: "Airflow runs the steps of a machine learning workflow, from preparing data to training, deployment, and evaluation."
overview:
    what: "Prepare training data, train and test machine learning models, and use them to make predictions."
    why: "Models become less accurate as the data changes, so they have to be retrained and tested regularly. Airflow runs this work on a schedule or when new data arrives, with the ML tools you already use. On Airflow 3.3 and later, a retry can reconnect to a training job that is still running."
weight: 30
logo: "mlops.png"
blocktype: use-case
---

<div style="display: flex; justify-content: center; align-items: center;">

# Use Airflow for Machine Learning Operations (MLOps)

</div>

Use Airflow for MLOps when models have to be trained, tested, deployed, and run regularly, with each step depending on the one before it.

Machine Learning Operations (MLOps) covers the work needed to run machine learning models in production. Apache Airflow can orchestrate these steps, and works with the ML tools you choose. For pipelines that use large language models, see [Document Processing](/use-cases/document-processing/) and [AI Agents](/use-cases/ai-agents/).

</br>

## Why use Airflow for MLOps?

Airflow is a good fit for MLOps for several reasons:

- **Durability**: Training a model can take hours. On Airflow 3.3 and later, if a worker stops while a job is running on Kubernetes or Databricks, the retried task can reconnect to that job instead of starting it again.
- **One workflow for the whole process**: Airflow can run every step, from preparing the data and training the model to deployment, predictions, and evaluation.
- **Each model runs when it needs to**: Some models run several times a day, and others once a month. Airflow can run each one on its own schedule, or [when its input data is updated](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/asset-scheduling.html).
- **Each step gets the resources it needs**: Training and predictions can run in their own containers or on larger machines, separate from the rest of the pipeline.
- **You can add models without starting over**: Dags are Python code, so you can generate them from a list of models instead of writing each one by hand.
- **Problems are found early**: Airflow can check data quality before a model runs, and check the results for drift afterward. It can then alert the team, or ask a person to review the results.

</br>

## Airflow features for MLOps

These Airflow features are useful for MLOps:

- **[Durable execution](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/resumable-tasks.html)** (Airflow 3.3 and later): A task can save its progress, or the ID of a job it started, so that a retry continues from there.
- **[Retry policies](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/tasks.html#retry-policies)** (Airflow 3.3 and later): Set what happens for each kind of error, such as waiting after a rate limit or stopping when credentials have expired. A model can also [read the error and classify it](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/retry_policies.html), and your settings for each category decide what happens next.
- **[Dynamic task mapping](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/dynamic-task-mapping.html)**: Create one task per model, customer, or set of parameters at runtime, and run them in parallel.
- **[Backfills](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/backfill.html)**: Run a pipeline for past dates, for example to rebuild training data after you change a feature. In Airflow 3, you can start a backfill from the UI, the API, or the command line.
- **[Runs on request](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dag-run.html#external-triggers)**: An application can start a Dag through the API when it needs a prediction. In Airflow 3, these runs don't need their own date, so many can run at the same time.
- **[Waiting for a result](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dag-run.html#wait-for-a-dag-run)** (experimental): An application can wait for a Dag run to finish and get its results, such as a prediction.
- **[Human-in-the-Loop](https://airflow.apache.org/docs/apache-airflow/stable/tutorial/hitl.html)** (Airflow 3.1 and later): Pause a run until a person reviews the result, for example before a new model is deployed.
- **[Notifications](https://airflow.apache.org/docs/apache-airflow-providers/core-extensions/notifications.html)**: Send an alert to the tools your team uses when a run fails.
- **[Airflow providers](https://airflow.apache.org/docs/apache-airflow-providers/index.html)**: Airflow providers extend core Airflow functionality with additional modules to simplify integration with popular data tools, including many popular MLOps tools. You can find a list of active providers [here](https://airflow.apache.org/docs/#active-providers).

</br>

## Example Dags for MLOps

- **Train, tune, and test a model on Amazon SageMaker**: Preprocess the data, train, register, and tune a model, then run a batch transform. See the [operator guide](https://airflow.apache.org/docs/apache-airflow-providers-amazon/stable/operators/sagemaker.html) and the [Dag code](https://airflow.apache.org/docs/apache-airflow-providers-amazon/stable/_modules/tests/system/amazon/aws/example_sagemaker.html).
- **Train a model on Google Cloud Vertex AI**: Run a training job in a custom container. See the [operator guide](https://airflow.apache.org/docs/apache-airflow-providers-google/stable/operators/cloud/vertex_ai.html) and the [Dag code](https://airflow.apache.org/docs/apache-airflow-providers-google/stable/_modules/tests/system/google/cloud/vertex_ai/example_vertex_ai_custom_container.html).

</br>

## Talks from the Airflow community

These Airflow Summit talks show how people use Airflow for MLOps. Read [how the talks are selected](/use-cases/#how-talks-are-selected).

- **[Orchestrating 100 ML Models using Airflow](https://airflowsummit.org/sessions/2026/orchestrating-100-ml-models-using-airflow/)**, Ryan Stevens (Ramp), Airflow Summit 2026. Ramp grew from a few models to nearly 100 in production. The talk covers data quality checks, scheduling based on data updates, and Slack notifications for debugging. [Video](https://www.youtube.com/watch?v=bqwHms5f0gg)
- **[Taming the MLOps Zoo: Orchestrating and Monitoring Models with Airflow](https://airflowsummit.org/sessions/2026/taming-the-mlops-zoo-orchestrating-and-monitoring-models-with-airflow/)**, Lindy Bustabad (Pendo), Airflow Summit 2026. Pendo runs different kinds of models on different schedules, and checks them daily for drift and data problems. An agent suggests which problem to look at first. [Slides](https://airflowsummit.org/slides/2026/taming-the-mlops-zoo-orchestrating.pdf) | [Video](https://www.youtube.com/watch?v=DW_qqXGDhTI)
- **[Enhancing Small Retailer Visibility: Machine Learning Pipelines with Apache Airflow](https://airflowsummit.org/sessions/2025/enhancing-small-retailer-visibility/)**, Hannah Lundrigan (Trackfly), Airflow Summit 2025. Trackfly trains models to classify products from many retailers' sales systems. Dags are generated for each industry, and people review the results. [Slides](https://airflowsummit.org/slides/2025/enhancing-small-retailer-visibility-machine-learning-pipelines-with-apache-airflow.pdf) | [Video](https://www.youtube.com/watch?v=8SzFZUP-hM0)
- **[Orchestrating Travel Insights: Priceline's MLOps with Airflow](https://airflowsummit.org/sessions/2025/orchestrating-travel-insights-priceline/)**, Priyanka Samanta (Priceline) and Piotr Wieczorek, Airflow Summit 2025. Priceline runs its full ML pipeline with Airflow, from data preparation and training to deployment, serving, and evaluation. [Video](https://www.youtube.com/watch?v=mB2lZLIVGHE)
- **[A Game of Constant Learning & Adjustment: Orchestrating ML Pipelines at the Philadelphia Phillies](https://airflowsummit.org/sessions/2024/a-game-of-constant-learning-adjustment-orchestrating-ml-pipelines-at-the-philadelphia-phillies/)**, Mike Hirsch and Sophie Keith (Philadelphia Phillies), Airflow Summit 2024. The Phillies use Airflow to train, test, evaluate, and deploy models for baseball research. Analysts can focus on the research instead of the infrastructure. [Video](https://www.youtube.com/watch?v=TH0SSdAZGPg)
