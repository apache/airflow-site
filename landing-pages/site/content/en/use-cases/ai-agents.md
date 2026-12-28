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

Use Airflow for AI agents when an agent needs governed access to company data, has to recover from failures, or runs as one step in a larger pipeline.

Developers can build agents with agent SDKs such as the OpenAI Agents SDK, the Claude Agent SDK, Google's Agent Development Kit, or Pydantic AI. The SDK owns the agent loop. To be useful in an enterprise, an agent also has to read from systems such as a data warehouse, a storage bucket, or Salesforce, and sometimes update them. Airflow already reaches these systems through connections your organization has set up and governs. The [Common AI provider](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/index.html) lets an agent use these pre-existing connections to read data and make explicitly permitted updates.

You can continue building the agent in the SDK of your choice, or deploy an agent you have already built to production using Airflow. Common AI provides tools backed by Airflow connections, and the agent gets only the tools and actions it is allowed to use. Airflow runs the agent as a task with retries, approvals, and logs. As production needs grow, Airflow adds orchestration, durability, and automated recovery. The OpenAI Agents SDK's own guide lists Airflow as a way to [run agents durably](https://openai.github.io/openai-agents-python/running_agents/#apache-airflow).

</br>

## Why use Airflow for AI agents?

- **Durability**: Multi-step work can resume from completed progress, instead of restarting. On Airflow 3.3 and later, a retried agent task can replay the model and tool calls that already finished, so you don't pay for the same model calls twice.
- **Automated recovery**: Agents fail for different reasons, and each one needs a different response. After a rate limit, Airflow can wait and try again. When a model provider is down, the agent can switch to another one. When credentials have expired, the task can stop and alert someone.
- **Connections your organization already governs**: An agent's tools log in through Airflow connections, so the model never sees the credentials, and you reuse access your organization has already set up and reviewed.
- **Only the actions you allow**: You choose what each tool can reach. A SQL tool can be limited to named tables and read-only queries, a storage tool to one prefix of a bucket, and a hook tool to the methods you list, for example selected methods of the Salesforce hook.
- **A person approves changes**: Mark a tool as needing approval, and on Airflow 3.4 and later the task pauses in Required Actions until someone approves the call.
- **The workflow can change while it runs**: An agent's next step often depends on what it just found. A Dag can create tasks from an earlier result, let a model choose which path to take, and repeat steps until the result is good enough. You still see every step in the Airflow UI.
- **Costs are controlled**: An agent decides for itself how many model and tool calls to make. You can limit what each agent task uses, and the task fails if it goes over the limit.
- **Results can be evaluated**: Models can be wrong, so their results need to be checked. A later task in the Dag can score an agent's result, and the Dag can then repeat the work or ask a person to review it.

</br>

## Airflow features for AI agents

- [**Durable execution**](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/durable_execution.html) (Airflow 3.3 and later): On a retry, an agent can pick up where its last run stopped. Set retries on the task to use it.
- [**LLM-based retry policies**](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/retry_policies.html) (Airflow 3.3 and later): Turn your team's on-call runbook into a retry policy. A model reads the error and follows your instructions to decide whether to retry the task, and how long to wait. You can also have the model only choose a category, and set the action for each category yourself.
- [**Provider fallback**](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/recovery.html): When a model provider is down or limits your requests, an agent can continue with another provider and keep the work it has done.
- [**Frontier and open models**](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/self_hosted_models.html): Use frontier models from providers such as Anthropic, Google, and OpenAI, or run open-weight and open source models on your own infrastructure to control cost or keep data private. Each agent task can use a different model.
- [**Usage limits**](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/operators/agent.html#agent-usage-budget): Limit the tokens, requests, tool calls, or estimated cost of an agent task.
- [**Prompt caching**](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/operators/agent.html#agent-prompt-caching): Agents send the same instructions to the model many times. Caching is on by default, and Anthropic, OpenAI, and Gemini models charge less for the repeated part.
- [**Evaluations**](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/local_development.html): Before you change a prompt, run the agent from your Dag against a set of questions with known answers.
- [**Connections**](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/connections.html): Credentials for databases, object storage, and business applications, managed in one place and available to agents through Common AI [toolsets](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/toolsets/index.html).
- [**MCP servers**](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/toolsets/mcp.html): Give an agent the tools from a Model Context Protocol (MCP) server, using an Airflow connection.
- [**Agent skills**](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/toolsets/skills.html) (experimental): Give an agent written instructions for specific kinds of work. It loads each one only when it needs it, which saves tokens.
- [**Managed agents**](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/toolsets/managed_agent.html) (experimental): Let an agent in Airflow call one that runs on Amazon Bedrock AgentCore, Databricks, or Google Vertex AI Agent Engine.
- **Agents on your data platform**: Run an agent hosted on your data platform as a task in a Dag, next to the pipelines that prepare its data. See the guides for [Databricks agents](https://airflow.apache.org/docs/apache-airflow-providers-databricks/stable/operators/agent.html) and [Snowflake Cortex Agents](https://airflow.apache.org/docs/apache-airflow-providers-snowflake/stable/operators/cortex_agent.html).
- [**Human-in-the-Loop**](https://airflow.apache.org/docs/apache-airflow/stable/tutorial/hitl.html) (Airflow 3.1 and later): Pause a run until a person reviews an agent's result or chooses what happens next.
- [**Dynamic task mapping**](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/dynamic-task-mapping.html): Create tasks at runtime from an earlier result, for example one agent for each question a model comes up with, and run them in parallel.
- [**LLM branching**](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/operators/llm_branch.html): Let a model choose which tasks run next. It chooses from the paths you have defined in the Dag.
- [**Loops**](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/loops.html) (Airflow 3.4 and later): Repeat a group of tasks until a condition is met, for example until an evaluation passes. You set the maximum number of repeats.
- **Scheduling and orchestration**: Run an agent on a schedule, when new data arrives, or as one step in a larger pipeline.
- [**Tracing**](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/observability.html) (experimental): Record an agent's model and tool calls as OpenTelemetry spans.

Durable execution, usage limits, and toolsets work with `AgentOperator` and `@task.agent`. The [agent frameworks guide](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/frameworks/index.html) covers adapters (experimental) for agents built with other SDKs, and [securing agent tools](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/agent_security.html) explains how to limit what an agent can reach.

</br>

## Example Dags for AI agents

- **Explain a change in revenue**: An agent queries two warehouse tables with read-only access, runs its analysis in a sandbox, and returns the suspected cause and how confident it is. See the [walkthrough](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/use_cases/explain_revenue_anomaly.html) and the [Dag code](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/_modules/airflow/providers/common/ai/example_dags/example_sandbox_toolset.html).
- **Research a question**: A person edits the question first, an agent decides which tools to call, and a person approves the report before it is delivered. See the [walkthrough](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/use_cases/research_agent_with_review.html) and the [Dag code](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/_modules/airflow/providers/common/ai/example_dags/example_langchain_tool_agent.html).

</br>

## Talks from the Airflow community

These Airflow Summit talks show how people use Airflow for AI agents. Read [how the talks are selected](/use-cases/#how-talks-are-selected).

- **[Beyond Containers: Securely Orchestrating AI Agents with Strong Isolation in Airflow](https://airflowsummit.org/sessions/2026/beyond-containers-securely-orchestrating-ai-agents-with-strong-isolation-in-airflow/)**, Uriel Muñoz and Diego Zimmerman (Marvik), Airflow Summit 2026. This talk compares four ways to isolate agent tasks on Kubernetes, from standard containers to separate virtual machines, and the cost of each. [Slides](https://airflowsummit.org/slides/2026/beyond-containers-securely-orchestrating.pdf) | [Video](https://www.youtube.com/watch?v=iq-PKEilACA)
- **[Airflow as a Platform for Agentic AI Digital Products Within Enterprises](https://airflowsummit.org/sessions/2025/airflow-as-a-platform-for-agentic-ai/)**, Peeyush Rai (Weav.ai) and Vikram Koka, Airflow Summit 2025. An insurance workflow gathers the financial data needed for a decision, and uses human review to handle AI hallucinations. [Video](https://www.youtube.com/watch?v=fE1lCSH8rxM)
- **[Applying Airflow to drive the digital workforce in the Enterprise](https://airflowsummit.org/sessions/2025/applying-airflow-to-drive-the-digital-workforce-in-the-enterprise/)**, Shoubhik Bose (Red Hat), Airflow Summit 2025. Red Hat extended its data platform from business analytics to AI agents. The talk covers the architecture decisions and the problems solved along the way. [Video](https://www.youtube.com/watch?v=FGzWD9ouYRQ)
