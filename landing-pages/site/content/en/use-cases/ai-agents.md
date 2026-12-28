---
title: "AI Agents"
linkTitle: "AI Agents"
usecasedescription:
    text: "Agents built in the SDK you choose can reach enterprise data through the Airflow connections your organization already governs."
overview:
    what: "Run AI agents on work such as researching a question or explaining a change in revenue."
    why: "Agents need access to company data, and they can make mistakes or fail partway through. Airflow can limit what each agent can reach, let a person approve its actions, and continue a failed run from where it stopped."
weight: 50
logo: "ai-agents.png"
blocktype: use-case
---

<div style="display: flex; justify-content: center; align-items: center;">

# Use Airflow for AI Agents

</div>

Developers can build agents with agent SDKs such as the OpenAI Agents SDK, the Claude Agent SDK, Google's Agent Development Kit, or Pydantic AI. The SDK owns the agent loop. To be useful in an enterprise, an agent also has to read from systems such as a data warehouse, a storage bucket, or Salesforce, and sometimes update them. Airflow already reaches these systems through connections your organization has set up and governs. The [Common AI provider](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/index.html) lets an agent use these pre-existing connections to read data and make explicitly permitted updates.

You can continue building the agent in the SDK of your choice, or deploy an agent you have already built to production using Airflow. Common AI provides tools backed by Airflow connections, and the agent gets only the tools and actions it is allowed to use. Airflow runs the agent as a task with retries, approvals, and logs. As production needs grow, Airflow adds orchestration, durability, and automated recovery. The OpenAI Agents SDK's own guide lists Airflow as a way to [run agents durably](https://openai.github.io/openai-agents-python/running_agents/#apache-airflow).

</br>

## Why use Airflow for AI agents?

- **Connections your organization already governs**: An agent's tools log in through Airflow connections, so the model never sees the credentials, and you reuse access your organization has already set up and reviewed.
- **Only the actions you allow**: You choose what each tool can reach. A SQL tool can be limited to named tables and read-only queries, a storage tool to one prefix of a bucket, and a hook tool to the methods you list, for example selected methods of the Salesforce hook.
- **A person approves changes**: Mark a tool as needing approval, and on Airflow 3.4 and later the task pauses in Required Actions until someone approves the call.
- **Durability**: Multi-step work resumes from completed progress, instead of restarting. When a task is retried, model and tool calls that already finished are replayed from a journal, so finished updates aren't made again and finished model calls aren't paid for again.
- **Recovery that fits the failure**: A retry doesn't have to repeat the same call right away. On Airflow 3.3 and later, a retry policy decides from the error whether to retry and how long to wait, for example after a rate limit. When a model provider returns errors, Common AI can send the request to the same model on another provider.

</br>

## Airflow features for AI agents

- [**Connections**](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/connections.html): Credentials for databases, object storage, and business applications, managed in one place and available to agents through Common AI [toolsets](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/toolsets/index.html).
- [**Human-in-the-Loop**](https://airflow.apache.org/docs/apache-airflow/stable/tutorial/hitl.html): Required Actions let a person approve or reject what an agent wants to do before it happens.
- [**Durable execution**](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/durable_execution.html): Retries pick up where an agent run stopped. On Airflow 3.3 and later this needs no configuration. Earlier versions keep the journal in object storage.
- [**Retry policies and provider fallback**](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/retry_policies.html): Decide from the error whether and when to retry, and move to another model provider when one is failing.
- **Scheduling and orchestration**: Run an agent on a schedule, when new data arrives, or as one step in a larger pipeline. Its traces are recorded as the task's OpenTelemetry spans.

Support for these features differs by SDK. The [agent frameworks guide](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/frameworks/index.html) says what each one covers, and [securing agent tools](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/agent_security.html) explains how to limit what an agent can reach.
