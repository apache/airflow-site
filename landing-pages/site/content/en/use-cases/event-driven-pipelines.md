---
title: "Event-Driven Pipelines"
linkTitle: "Event-Driven Pipelines"
usecasedescription:
    text: "Airflow can start a pipeline when something happens, such as a file arriving or a message landing in a queue."
overview:
    what: "Start work when something happens, such as a file arriving, a message landing in a queue, or another team finishing its data."
    why: "Data often doesn't arrive on a schedule. Airflow 3 can watch for events and start the right Dag soon after they happen, with the same retries, logs, and alerts as your scheduled work."
weight: 15
logo: "event-driven-pipelines.png"
blocktype: use-case
---

<div style="display: flex; justify-content: center; align-items: center;">

# Use Airflow for event-driven pipelines

</div>

Use Airflow for event-driven pipelines when a new file, a message in a queue, or an update to your data should start a workflow.

Many pipelines run on a schedule, such as every hour or every night. However, a lot of data doesn't arrive on a schedule. A customer uploads a file, an order is placed, or another team finishes its work, and the pipeline should start then.

Airflow started with scheduled batch jobs, and has since evolved to support event-driven workflows as first-class objects. Since Airflow 2.4, a Dag can run when another Dag updates its data. Airflow also supports events that occur outside it, in other parts of the data ecosystem. Since Airflow 2.9, other systems can report events through the REST API. Since Airflow 3.0, Airflow can also watch message queues itself, such as Apache Kafka or Amazon SQS.

</br>

## Why use Airflow for event-driven pipelines?

Airflow is a good fit for event-driven pipelines for several reasons:

- **Work starts when the data arrives**: With a schedule, new data waits for the next run, and then waits again at each pipeline that follows. With events, each Dag starts soon after the data it needs is ready.
- **Fewer empty runs**: A Dag that checks for new files every five minutes runs 288 times a day, even if only a few files arrive. An event-driven Dag runs when there is work to do.
- **Less to build and maintain**: Before Airflow 3, starting a Dag from a queue usually meant running a separate job to read the queue and call the Airflow API. Airflow can now watch the queue itself.
- **Teams can work independently**: One team can publish a message when its data is ready, and another team's Dag can start from it, even if each team has its own Airflow deployment.
- **Events and schedules work together**: The same Airflow deployment runs both, and a single Dag can use both. You see every run in the same place, with the same retries, logs, and alerts.

Airflow starts and manages the work that follows an event. It works alongside stream processing systems, which handle each record in a stream within milliseconds.

</br>

## Airflow features for event-driven pipelines

These Airflow features are useful for event-driven pipelines:

- **[Asset Watchers](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/event-scheduling.html)** (Airflow 3.0 and later): An Asset Watcher monitors something outside Airflow, such as a message queue. When an event arrives, it updates an Asset, which can start the Dags that depend on it.
- **[One run for each event](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/asset-scheduling.html#controlling-dagrun-creation-per-asset-event)** (Airflow 3.4 and later): By default, a Dag that depends on one Asset runs once for each event, so each file or message gets its own run.
- **[One interface for message queues](https://airflow.apache.org/docs/apache-airflow-providers-common-messaging/stable/triggers.html)**: The same trigger works with [Apache Kafka](https://airflow.apache.org/docs/apache-airflow-providers-apache-kafka/stable/message-queues/index.html), [Amazon SQS and Kinesis](https://airflow.apache.org/docs/apache-airflow-providers-amazon/stable/message-queues/index.html), [Google Cloud Pub/Sub](https://airflow.apache.org/docs/apache-airflow-providers-google/stable/message-queues/index.html), and [Azure Service Bus](https://airflow.apache.org/docs/apache-airflow-providers-microsoft-azure/stable/message-queues/index.html). Your tasks can read the contents of the message.
- **[Asset events from the REST API](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/asset-scheduling.html#push-based-scheduling-rest-api)**: Another application can tell Airflow that data has changed, without using a queue.
- **[Combined conditions](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/asset-scheduling.html#advanced-asset-scheduling-with-conditional-expressions)**: A Dag can wait for all of several Assets, run when any one of them is updated, or [combine Assets with a schedule](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/asset-scheduling.html#combining-asset-and-time-based-schedules).
- **[Asset partitions](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/assets.html#asset-partitions)** (Airflow 3.2 and later): A task or a REST API call can say which part of the data changed, such as one day or one region, so that a Dag can process only that part.
- **[Wait for a full set of data](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/assets.html#rollup-mappers)** (Airflow 3.3 and later): A Dag can wait until every part of a period has arrived, such as all 24 hours of a day.
- **[Kafka messages that are saved first](https://airflow.apache.org/docs/apache-airflow-providers-apache-kafka/stable/triggers.html#kafkasharedstreamtrigger)** (Airflow 3.3 and later): The shared Kafka trigger marks a message as read only after Airflow has saved the event.

</br>

## Example Dags for event-driven pipelines

- **Run a Dag when a file appears**: Watch for flag files on disk, and use them to start a Dag. The watcher deletes each file after it finds it. You can try this without a message queue. See the [guide](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/event-scheduling.html) and the [Dag code](https://airflow.apache.org/docs/apache-airflow/stable/_modules/airflow/example_dags/example_asset_with_watchers.html).
- **Run a Dag from an Amazon SQS message**: See the [guide](https://airflow.apache.org/docs/apache-airflow-providers-common-messaging/stable/triggers.html), which also shows how to read the message in a task, and the [Dag code](https://airflow.apache.org/docs/apache-airflow-providers-common-messaging/stable/_modules/tests/system/common/messaging/example_message_queue_trigger.html).
- **Run a Dag from an Apache Kafka message**: Check each message with your own function, and run the Dag for the ones you want. See the [guide](https://airflow.apache.org/docs/apache-airflow-providers-apache-kafka/stable/message-queues/index.html) and the [Dag code](https://airflow.apache.org/docs/apache-airflow-providers-apache-kafka/stable/_modules/tests/system/apache/kafka/example_dag_kafka_message_queue_trigger.html).
- **Run a Dag from a Google Cloud Pub/Sub message**: See the [guide](https://airflow.apache.org/docs/apache-airflow-providers-google/stable/message-queues/index.html) and the [Dag code](https://airflow.apache.org/docs/apache-airflow-providers-google/stable/_modules/tests/system/google/event_scheduling/example_event_schedule_pubsub.html).

</br>

## Talks from the Airflow community

These Airflow Summit talks show how people use Airflow for event-driven pipelines. Read [how the talks are selected](/use-cases/#how-talks-are-selected).

- **[From Cron to Assets: Event-Driven Drone Telemetry Ingestion with Airflow](https://airflowsummit.org/sessions/2026/from-cron-to-assets-event-driven-drone-telemetry-ingestion-with-airflow/)**, Charles Adetiloye and Bryan Johns (MavenCode), Airflow Summit 2026. Each drone flight is processed when its log finishes uploading, instead of checking every five minutes. The talk also covers how to avoid processing a file that is only partly uploaded. [Slides](https://airflowsummit.org/slides/2026/from-cron-to-assets-event-driven.pdf) | [Video](https://www.youtube.com/watch?v=hFA6eNBM1mM)
- **[Airflow to the rescue: managing chemical emergencies](https://airflowsummit.org/sessions/2026/airflow-to-the-rescue-managing-chemical-emergencies/)**, Eloi Codina Torras (Meteosim), Airflow Summit 2026. During a chemical emergency, a Dag decides which simulations to run and publishes the results in less than two minutes. The same Airflow deployment also runs daily weather forecasts on a schedule. [Slides](https://airflowsummit.org/slides/2026/airflow-to-the-rescue-managing-chemical-emergencies.pdf) | [Video](https://www.youtube.com/watch?v=Tp2TNKunGDw)
- **[Why Datadog Chose Airflow 3: Multi-Tenancy, Observability, and the Future of Event-Driven Workflows](https://airflowsummit.org/sessions/2025/event-driven-partition-aware-modern-orchestration-with-airflow-at-datadog/)**, Julien Le Dem and Zach Gottesman (Datadog), Airflow Summit 2025. Datadog moved from an orchestrator built in-house to Airflow 3. Its pipelines can start when a new part of the data is ready, instead of at a fixed time. [Video](https://www.youtube.com/watch?v=wJJMNeFN-E8)
