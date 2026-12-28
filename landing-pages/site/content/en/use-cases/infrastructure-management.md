---
title: "Infrastructure Management"
linkTitle: "Infrastructure Management"
usecasedescription:
    text: "With Airflow you can set up, manage, and tear down your infrastructure when you need it."
overview:
    what: "Set up new servers, find and repair the ones that fail, and create cloud resources such as clusters only while they are needed."
    why: "This work has many steps, long waits, and frequent failures. Airflow runs the steps in order, shows you where each one stands, and can shut down temporary resources when the work ends, even if it fails."
weight: 60
logo: "infrastructure-management.png"
blocktype: use-case
---

<div style="display: flex; justify-content: center; align-items: center;">

# Use Airflow for Infrastructure Management

</div>

Use Airflow for infrastructure management when servers, clusters, or other resources have to be set up, repaired, or removed through a series of steps.

Airflow can work with systems that have an API, so you can use it to manage your infrastructure. This includes physical servers in your own data centers, which have to be set up, diagnosed, and repaired, as well as Kubernetes or Spark clusters running in the cloud. Since Airflow 2.7, setup and teardown tasks can create infrastructure just before it is needed, and remove it afterward.

</br>

## Why use Airflow for Infrastructure Management?

Airflow is a good fit for infrastructure management for several reasons:

- **It can manage servers at scale**: A Dag can set up a new server, or diagnose one that has failed and bring it back into service. The same Dag can run for each server, without someone doing every step by hand.
- **It handles long waits**: Infrastructure work spends much of its time waiting for machines and other systems. Airflow tasks can [wait without holding a worker](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/deferring.html).
- **You can restart from the step that failed**: When one step fails, you can fix the problem and rerun that step, instead of starting again. A Dag can also take a different path after a failure, such as rolling back a change.
- **Resources are cleaned up**: Airflow can create a cluster for one job and remove it when the job ends, so that idle resources do not add cost.
- **You can see what is happening**: Each step has its own status and logs in the Airflow UI, instead of being spread across several systems.
- **It works with the tools you have**: Airflow can manage the order of the work, while your existing automation tools make the changes on each machine.
- **It can run where the equipment is**: With the [Edge Executor](https://airflow.apache.org/docs/apache-airflow-providers-edge3/stable/index.html), tasks can run on machines in other data centers or labs, managed from one Airflow deployment.

</br>

## Airflow features for Infrastructure Management

These Airflow features are useful for infrastructure management:

- [**Setup/teardown tasks**](https://airflow.apache.org/docs/apache-airflow/stable/howto/setup-and-teardown.html) (Airflow 2.7 and later): Create the resources a task needs, such as a Spark cluster, before it runs, and remove them afterward, even if the task fails.
- [**Deferrable operators**](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/deferring.html): A task can wait for a cluster to start or a job to finish without holding a worker, so many tasks can wait at the same time.
- [**Durable execution**](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/resumable-tasks.html) (Airflow 3.3 and later): A task can save its progress, such as the ID of a job it started. If the task is retried, it can continue with that job instead of starting another one.

</br>

## Example Dags for Infrastructure Management

- **Setup and teardown tasks**: Mark tasks as setup or teardown, and nest them in task groups. See the [guide](https://airflow.apache.org/docs/apache-airflow/stable/howto/setup-and-teardown.html) and the [Dag code](https://airflow.apache.org/docs/apache-airflow/stable/_modules/airflow/example_dags/example_setup_teardown_taskflow.html).
- **Run a job on a temporary Amazon EMR cluster**: Create a cluster, run steps on it, and terminate it when they finish, even if a step fails. See the [operator guide](https://airflow.apache.org/docs/apache-airflow-providers-amazon/stable/operators/emr/emr.html) and the [Dag code](https://airflow.apache.org/docs/apache-airflow-providers-amazon/stable/_modules/tests/system/amazon/aws/example_emr.html).

</br>

## Talks from the Airflow community

These Airflow Summit talks show how people use Airflow for infrastructure management. Read [how the talks are selected](/use-cases/#how-talks-are-selected).

- **[Unlocking the Power of Airflow Beyond Data Engineering at Cloudflare](https://airflowsummit.org/sessions/2024/unlocking-the-power-of-airflow-beyond-data-engineering-at-cloudflare/)**, Jet Mariscal (Cloudflare), Airflow Summit 2024. Cloudflare uses Airflow to diagnose and recover bare metal servers automatically. It also sets up new servers without manual steps, to roll out GPUs in more than 150 cities. [Video](https://www.youtube.com/watch?v=zm9XfM3F0eg)
- **[DAGs Move Robots: Closed‑Loop Orchestration for Silicon Validation Labs with Airflow](https://airflowsummit.org/sessions/2026/dags-move-robots-closed-loop-orchestration-for-silicon-validation-labs-with-airflow/)**, Dheeraj Turaga, Deva Madhavan, and Shubham Raj (Qualcomm), Airflow Summit 2026. Airflow schedules robots and test equipment in chip validation labs around the world. It replaced reservations kept in spreadsheets. [Slides](https://airflowsummit.org/slides/2026/dags-move-robots-closed.pdf) | [Video](https://www.youtube.com/watch?v=tNDZHpU3aAA)
- **[Migrating Airflow 2 to 3 for Infrastructure Operations at Scale](https://airflowsummit.org/sessions/2026/migrating-airflow-2-to-3-for-infrastructure-operations-at-scale/)**, Ethan (Tianyang) Lin and Rumeysa Ozaydin (Bloomberg), Airflow Summit 2026. Bloomberg uses Airflow to provision, configure, patch, and retire a large fleet of machines. The talk covers what it took to move that work to Airflow 3. [Slides](https://airflowsummit.org/slides/2026/migrating-airflow-2-to-3-for-infrastructure-operations-at-scale.pdf) | [Video](https://www.youtube.com/watch?v=oIygsh9_De0)
- **[Stabilizing LinkedIn Continuous Deployment on Airflow](https://airflowsummit.org/sessions/2026/stabilizing-linkedin-continuous-deployment-on-airflow/)**, Wensi Hu and Pooja Pal (LinkedIn), Airflow Summit 2026. LinkedIn deploys thousands of services with Airflow. The talk covers failover between clusters and faster rollbacks. [Video](https://www.youtube.com/watch?v=Frs0er4c4x8)
- **[Navigating Secure and Cost-Efficient Flink Batch on Kubernetes with Airflow](https://airflowsummit.org/sessions/2025/navigating-secure-and-cost-efficient-flink-batch-on-kubernetes-with-airflow/)**, Purshotam Shah and Prakash Nandha Mukunthan (Yahoo), Airflow Summit 2025. Airflow creates a separate Flink cluster for each batch job, and removes it as soon as the job finishes, so that idle clusters don't add cost. [Slides](https://airflowsummit.org/slides/2025/navigating-secure-and-cost-efficient-flink-batch-on-kubernetes-with-airflow.pdf) | [Video](https://www.youtube.com/watch?v=rYyVHzFEyM8)
