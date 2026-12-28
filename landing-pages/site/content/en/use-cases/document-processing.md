---
title: "Document Processing"
linkTitle: "Document Processing"
usecasedescription:
    text: "Turn documents into current, searchable data that AI applications can answer from."
overview:
    what: "Read filings, reports, manuals, and other documents, and index them so that AI applications can answer questions from them."
    why: "Documents are added and changed all the time, and the index has to keep up with them. Airflow updates the index on a schedule or when new files arrive, and a retry can continue from the documents already finished."
weight: 40
logo: "document-processing.png"
blocktype: use-case
---

<div style="display: flex; justify-content: center; align-items: center;">

# Use Airflow for Document Processing

</div>

Use Airflow for document processing when many documents have to be turned into text, metadata, and embeddings, and kept up to date for AI applications.

Many AI applications answer questions from an organization's own documents, such as contracts, filings, reports, and manuals. Before an application can use them, the text has to be extracted from each document. The pipeline stores the key parts of that text as they were written, such as the clauses in a contract, along with metadata such as the source, date, and type of document. It also splits the text into passages and embeds them, so that the application can search by meaning. That work is repeated as documents are added or amended. Airflow runs it like any other data pipeline, on a schedule or when new files arrive, with retries and monitoring.

The [Common AI provider](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/index.html) adds operators for this work:

- **Load documents** (experimental): Read text, Markdown, CSV, JSON, PDF, and Word files from local disk or object storage, with appropriate metadata.
- **Analyze files with a model**: Send PDFs and images to a model and get structured results back.
- **Embed and retrieve** (experimental): Embed passages and retrieve them for a question, using the model provider of your choice.
- **Review before use**: Optionally, have a person approve a model's output before the pipeline continues.

</br>

## Why use Airflow for document processing?

- **Durability**: Reading and embedding a large set of documents takes time and calls rate-limited services. Set the number of retries, and Airflow retries failed tasks for you. You can also run one task for each document, so a bad file fails on its own instead of stopping the run. With `durable=True`, the [LlamaIndex embedding operator](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/operators/llamaindex_embedding.html) (experimental) reuses the batches it already embedded when it is retried.
- **Documents keep changing**: New and amended documents arrive all the time. Airflow can run ingestion on a schedule or when new files land, so the data an application answers from stays current.
- **Results can be checked before they are used**: A separate task can validate what a model extracted, or test the answers from a new index before it replaces the old one. Results the model is unsure about can go to a person, while the rest of the run continues.
- **Tool agnostic**: Airflow has providers for vector databases such as [pgvector](https://airflow.apache.org/docs/apache-airflow-providers-pgvector/stable/index.html), Weaviate, Pinecone, Qdrant, and OpenSearch, and works with many model providers.
- **Python native**: Libraries such as LlamaIndex and LangChain run directly in Airflow tasks.

</br>

## Airflow features for document processing

- [**Durable execution**](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/durable_execution.html): On a retry, an agent task can replay the model calls it already made. With `durable=True`, the LlamaIndex embedding operator (experimental) can reuse the batches it already finished.
- [**Retry policies**](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/tasks.html#retry-policies) (Airflow 3.3 and later): Set what happens for each kind of error, such as waiting after a rate limit or stopping when credentials have expired. A model can also [read the error and classify it](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/retry_policies.html), and your settings for each category decide what happens next.
- [**Dynamic task mapping**](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/dynamic-task-mapping.html): Create one task per file or per batch at runtime, so the pipeline adapts to however many documents arrive.
- [**Batch model calls**](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/operators/llm_batch.html): Send many documents to a model provider's batch API from one task, at about half the usual price per token. If the task is retried, it re-attaches to the batch it already submitted instead of paying for it again.
- [**Usage limits**](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/operators/agent.html#agent-usage-budget): Set a limit on the tokens, requests, or estimated cost of a `@task.llm` or `@task.agent` task. The task fails if it goes over the limit, so one unusual document can't run up a large bill.
- [**Assets**](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/asset-scheduling.html): Start the pipelines that use the index when new embeddings have been written, rather than at a fixed time.
- [**Human-in-the-Loop**](https://airflow.apache.org/docs/apache-airflow/stable/tutorial/hitl.html) (Airflow 3.1 and later): Pause a run in Required Actions until a person reviews a result, for example a value a model extracted from a contract.
- [**Document and RAG pipelines in Common AI**](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/rag_pipelines.html) (experimental): The provider's guide to loading, embedding, and retrieving documents.

</br>

## Use frontier models, open models, or both

Airflow works with frontier models from providers such as Anthropic, Google, and OpenAI. It also works with open models, including open-weight and open source models, that run on your own infrastructure. Each task can use its own connection, so one Dag can use both. For example, an open model can classify every document, and a frontier model can read the difficult ones.

There are two common reasons to run an open model yourself. One reason is cost. Processing a large set of documents takes many model calls, and with your own server you pay for the hardware instead of for each call. Another reason is sensitive data, since medical, financial, or legal records often can't be sent to an external model.

To use an open model, you run a model server such as Ollama, vLLM, or LM Studio, and point an Airflow connection at it. The [self-hosted models guide](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/self_hosted_models.html) covers each step, from starting the server to running your first Dag.

</br>

## Example Dags for document processing

- **Compare company filings**: Index each company's latest annual filing every week, search each filing in its own task, and have a person approve the report. See the [walkthrough](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/use_cases/compare_10k_filings.html) and the [Dag code](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/_modules/airflow/providers/common/ai/example_dags/example_llamaindex_10k.html).
- **Answer questions from PDFs**: One Dag updates the index every week, and another answers questions on demand and cites the passages it used. See the [walkthrough](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/use_cases/ask_questions_over_pdfs.html) and the [Dag code](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/_modules/airflow/providers/common/ai/example_dags/example_llamaindex_rag.html).
- **Classify customer reviews in bulk**: Send all the reviews to a model provider's batch API in one job, at about half the usual price. Airflow waits for the results without holding a worker. See the [walkthrough](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/use_cases/classify_reviews_in_bulk.html) and the [Dag code](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/_modules/airflow/providers/common/ai/example_dags/example_llm_batch.html).

</br>

## Talks from the Airflow community

These Airflow Summit talks show how people use Airflow for document processing. Read [how the talks are selected](/use-cases/#how-talks-are-selected).

- **[From Hours to Minutes: Orchestrating Local LLMs for Sensitive Data Pipelines with Apache Airflow](https://airflowsummit.org/sessions/2026/from-hours-to-minutes-orchestrating-local-llms-for-sensitive-data-pipelines-with-apache-airflow/)**, Chhayank Jain (Visa), Airflow Summit 2026. This talk covers seven patterns for extracting structured data from documents with locally hosted models, including batching, validation, safe retries, and sending uncertain results to a person. [Slides](https://airflowsummit.org/slides/2026/from-hours-to-minutes-orchestrating.pdf) | [Video](https://www.youtube.com/watch?v=b3DYOJbcjow)
- **[Orchestrating and Testing RAG Pipelines with Airflow](https://airflowsummit.org/sessions/2026/orchestrating-and-testing-rag-pipelines-with-airflow/)**, Shrividya Hegde, Airflow Summit 2026. New documents are loaded into a staging index, and the quality of the answers is tested. The production index is updated after every check passes. The example code is public. [Slides](https://airflowsummit.org/slides/2026/orchestrating-and-testing.pdf) | [Video](https://www.youtube.com/watch?v=msgNRIEDBnU)
- **[Breaking News with Data Pipelines: How Airflow and AI Power Investigative Journalism](https://airflowsummit.org/sessions/2025/breaking-news-with-data-pipelines/)**, Zdravko Hvarlingov and Ivan Nikolov (Financial Times), Airflow Summit 2025. The Financial Times turns financial disclosures by members of parliament, company filings, and government spending data into searchable data and alerts for its journalists. [Slides](https://airflowsummit.org/slides/2025/breaking-news-with-data-pipelines-how-airflow-and-ai-power-investigative-journalism.pdf) | [Video](https://www.youtube.com/watch?v=NCEfZL2Aqss)
- **[Designing Scalable Retrieval-Augmented Generation (RAG) Pipelines at SAP with Apache Airflow](https://airflowsummit.org/sessions/2025/designing-scalable-retrieval-augmented-generation-rag-pipelines-at-sap-with-apache-airflow/)**, Sagar Sharma (SAP), Airflow Summit 2025. SAP loads over a million documents for an AI assistant, adds metadata to them, and manages them as they change. [Video](https://www.youtube.com/watch?v=5EowstvMaqk)
- **[LLM-Powered Review Analysis: Optimising Data Engineering using Airflow](https://airflowsummit.org/sessions/2025/llm-powered-review-analysis/)**, Naseem Shah (Xena Intelligence), Airflow Summit 2025. Xena Intelligence collects public product reviews, and uses LLMs to extract sentiment, topics, and suggested improvements as structured data for reports. [Slides](https://airflowsummit.org/slides/2025/llm-powered-review-analysis-optimising-data-engineering-using-airflow.pdf) | [Video](https://www.youtube.com/watch?v=iw4PFPX7KdY)
- **[Customizing LLMs: Leveraging Technology to tailor GenAI using Airflow](https://airflowsummit.org/sessions/2024/customizing-llms-leveraging-technology-to-tailor-genai-using-airflow/)**, Vincent La, Jim Howard, and Moulay Zaidane Al Bahi Draidia (Laurel), Airflow Summit 2024. Laurel summarizes the documents, emails, and other work of lawyers and accountants into time entries that are ready to bill. The work runs on a schedule that keeps model costs down. [Slides](https://airflowsummit.org/slides/2024/91-customizing-llms.pdf) | [Video](https://www.youtube.com/watch?v=T8Leid9EoUI)
