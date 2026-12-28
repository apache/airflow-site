---
title: "Document Processing"
linkTitle: "Document Processing"
usecasedescription:
    text: "Turn PDFs and other documents into current, searchable data that AI applications can answer from."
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

For data teams, AI changes what the pipeline does. It does not change where it runs. Many AI applications answer questions from an organization's own documents, such as contracts, filings, reports, and manuals. Before a model can use them, each document has to be read, split into passages, embedded, and stored in a vector database. That work is repeated as documents are added or amended, so it is already pipeline-shaped. Airflow runs it like any other data pipeline, on a schedule or when new files arrive, with retries and monitoring.

The [Common AI provider](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/index.html) adds operators for each step:

- **Load documents**: Read text, Markdown, CSV, JSON, PDF, and Word files from local disk or object storage, with appropriate metadata.
- **Analyze files with a model**: Send PDFs and images to a model and get structured results back.
- **Embed and retrieve**: Embed passages and retrieve them for a question, using the model provider of choice.
- **Review before use**: Optionally, have a person approve a model's output before the pipeline continues.

Two worked examples in the provider's documentation show complete pipelines: [asking questions over PDFs](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/use_cases/ask_questions_over_pdfs.html) and [comparing 10-K filings](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/use_cases/compare_10k_filings.html).

</br>

## Why use Airflow for document processing?

- **Documents keep changing**: New and amended documents arrive all the time. Airflow can run ingestion on a schedule or when new files land, so the data an application answers from stays current.
- **Large loads can fail partway through**: Reading and embedding a large set of documents takes time and calls rate-limited services. Airflow retries failed tasks automatically. You can also run one task granularly, so a bad file fails on its own instead of stopping the run.
- **Tool agnostic**: Airflow has providers for vector databases such as [pgvector](https://airflow.apache.org/docs/apache-airflow-providers-pgvector/stable/index.html), Weaviate, Pinecone, Qdrant, and OpenSearch, and works with any model provider. You can change either one without rewriting the pipeline.
- **Python native**: Libraries such as LlamaIndex and LangChain run directly in Airflow tasks.

</br>

## Airflow features for document processing

- [**Dynamic task mapping**](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/dynamic-task-mapping.html): Create one task per file or per batch at runtime, so the pipeline adapts to however many documents arrive.
- [**Batch model calls**](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/operators/llm_batch.html): Send many documents to a model provider's batch API from one task. If the task is retried, it re-attaches to the batch it already submitted instead of paying for it again.
- [**Assets**](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/asset-scheduling.html): Start the pipelines that use the index when new embeddings have been written, rather than at a fixed time.
- [**Human-in-the-Loop**](https://airflow.apache.org/docs/apache-airflow/stable/tutorial/hitl.html): Pause a run in Required Actions until a person reviews a result, for example a value a model extracted from a contract.
- [**Document and RAG pipelines in Common AI**](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/rag_pipelines.html): The provider's guide to loading, embedding, and retrieving documents.
