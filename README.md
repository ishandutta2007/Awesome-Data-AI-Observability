# Awesome-Data-AI-Observability

# Top Data & AI Observability Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Data Quality Monitoring, Pipeline Lineage & Freshness, ML Drift Detection, LLM Traceability & AI Evaluation*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Data & AI Observability**. These tools continuously monitor data freshness, volume, schema drift, and column-level lineage across modern data stacks—while simultaneously tracking ML feature drift, embedding shifts, RAG hallucination rates, token latency, and LLM guardrails in production AI systems.

**Examples** include Databricks Lakehouse Monitoring, Monte Carlo, Arize AI, Fiddler AI, WhyLabs, Acceldata, IBM Databand, Elementary, Soda, and Bigeye (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for data quality & anomaly detection (`Great Expectations`, `Elementary`, `Soda Core`, `Deequ`), open lineage & metadata catalogs (`OpenLineage`, `Marquez`, `DataHub`, `OpenMetadata`), LLM tracing & RAG evaluation (`Arize Phoenix`, `Langfuse`, `Opik`, `Ragas`, `DeepEval`), and ML drift & statistical monitoring (`Evidently AI`, `whylogs`, `NannyML`, `Alibi Detect`) — ideal for data engineers, ML platform teams, and AI reliability engineers building sovereign observability pipelines.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Databricks Lakehouse Monitoring & AI Observability](https://databricks.com)**  
  Unified data and ML/LLM monitoring built directly into the Databricks Data Intelligence Platform, tracking table quality, statistical drift, and Unity Catalog lineage.

- **[Monte Carlo](https://montecarlodata.com)**  
  Enterprise Data + AI Observability platform providing automated anomaly detection across freshness, volume, schema, distribution, and end-to-end field-level lineage.

- **[Arize AI (Arize AX)](https://arize.com)**  
  Full-lifecycle AI observability and LLM evaluation platform uniting embedding drift visualization, agent trace debugging, prompt experimentation, and root-cause analysis.

- **[Fiddler AI](https://fiddler.ai)**  
  Enterprise AI Observability and Guardrails platform delivering real-time model performance monitoring, explainable AI (XAI), fairness auditing, and LLM safety protection.

- **[WhyLabs](https://whylabs.ai)**  
  Privacy-preserving AI and data observability platform powered by `whylogs` statistical profiling to detect data drift, model degradation, and LLM prompt injection/toxicity.

- **[Acceldata](https://acceldata.io)**  
  Enterprise Data Observability Cloud uniting compute/spend intelligence, multi-pipeline data reliability, schema reconciliation, and vector/AI data readiness.

- **[IBM Databand](https://ibm.com)**  
  Continuous data pipeline observability platform catching broken Airflow, Spark, dbt, and warehouse jobs early through metadata telemetry and SLA alerting.

- **[Soda Cloud](https://soda.io)**  
  Collaborative data quality and observability platform pairing declarative SodaCL checks with machine-learning anomaly detection and self-service incident workflows.

- **[Elementary Cloud](https://elementary-data.com)**  
  dbt-native data observability platform providing automated anomaly detection, test result visualization, column lineage, and Slack/Teams incident routing.

- **[Bigeye](https://bigeye.com)**  
  Enterprise data observability platform combining automated ML-tuned data quality thresholds, root-cause lineage, and pipeline reliability monitoring across hybrid warehouses.

## Open-Source GitHub Projects

- **[Arize Phoenix](https://github.com)**  
  Open-source AI observability and evaluation platform built on OpenTelemetry (`OpenInference`) for tracing LLM agents, debugging RAG retrieval, and running automated evals.

- **[Langfuse](https://github.com)**  
  Leading open-source LLM engineering and observability platform offering nested agent/chain traces, prompt management, cost/latency analytics, and LLM-as-a-judge evaluation.

- **[Great Expectations (GX Core)](https://github.com)**  
  The most widely adopted open-source Python framework for defining, validating, and documenting data quality assertions ("Expectations") across pandas, Spark, and SQL warehouses.

- **[Evidently AI](https://github.com)**  
  Open-source ML and LLM observability toolkit generating interactive reports and test suites for data drift, target drift, regression/classification quality, and text/RAG evaluation.

- **[OpenLineage](https://github.com)**  
  CNCF/LF AI & Data open standard for collecting and analyzing operational metadata and dataset/column lineage across Airflow, Spark, dbt, Flink, and Dagster.

- **[Marquez](https://github.com)**  
  Reference open-source metadata server and UI for OpenLineage providing real-time lineage graph exploration, job run history, and dataset schema evolution tracking.

- **[Elementary (dbt Package & CLI)](https://github.com)**  
  Open-source dbt-native data observability toolkit capturing dbt artifacts, running statistical volume/freshness/distribution anomaly tests, and generating HTML/Slack reports.

- **[Soda Core](https://github.com)**  
  Open-source Python library and CLI using human-readable YAML (`SodaCL`) to run automated data quality checks, schema validations, and freshness rules across SQL engines.

- **[Opik (Comet)](https://github.com)**  
  Open-source LLM evaluation and observability platform built for logging high-volume agent traces, running dataset experiments, and scoring hallucination/moderation metrics.

- **[Ragas](https://github.com)** & **[DeepEval](https://github.com)**  
  Popular open-source LLM and RAG evaluation frameworks providing unit-test-style metrics for faithfulness, context recall, answer relevancy, and hallucination detection.

- **[DataHub](https://github.com)** & **[OpenMetadata](https://github.com)**  
  Enterprise open-source metadata, data quality, and lineage platforms featuring built-in data profilers, column-level lineage graphs, and freshness/schema incident alerts.

- **[whylogs (WhyLabs)](https://github.com)**  
  Lightweight, zero-configuration open-source statistical profiling library generating mergeable data profiles (`whylogs` profiles) to detect drift in streaming and batch ML pipelines.

- **[NannyML](https://github.com)**  
  Open-source Python library specializing in post-deployment ML performance estimation (`CBPE` / `DLE`) when ground-truth labels are delayed or unavailable.

- **[PyDeequ (AWS)](https://github.com)**  
  Open-source Python/Apache Spark library built by AWS for running scalable unit tests, constraint verification, and anomaly detection on billion-row data lake tables.

- **[Alibi Detect (Seldon)](https://github.com)**  
  Open-source Python library focused on outlier, adversarial, and drift detection across tabular, image, text, and time-series machine learning workloads.

- **[OpenLLMetry (Traceloop)](https://github.com)**  
  Open-source set of OpenTelemetry extensions providing zero-code instrumentation for OpenAI, Anthropic, LangChain, LlamaIndex, and vector databases.

- **[YData Profiling](https://github.com)**  
  Standard open-source exploratory data analysis (EDA) and automated data quality profiling toolkit generating rich statistical HTML/JSON reports in one line of Python.

### Additional Strong Open-Source Options

- **[dbt (Data Build Tool)](https://github.com)** for built-in schema tests, source freshness checks, and modular SQL lineage contracts.
- **[Grafana](https://github.com)** + **[Prometheus / ClickHouse](https://github.com)** for unified infrastructure, data pipeline SLA, and LLM token-burn dashboards.
- **[MLflow (Tracing & Evaluate)](https://github.com)** for unified ML model registry, GenAI trace spans, and experiment comparison.
- **[Pandera](https://github.com)** for expressive, type-safe runtime schema and statistical validation of pandas, Polars, and PySpark DataFrames.
- Many community **Airflow / Dagster + Slack** alerting hooks for automated circuit-breaking when upstream data quality checks fail.

**Frameworks for building custom systems**: Combine **OpenLineage + Marquez / OpenMetadata** (end-to-end lineage & catalog), **Great Expectations / Soda Core / Elementary** (data quality & circuit-breakers), **Evidently AI / NannyML** (ML drift & performance), and **Langfuse / Arize Phoenix** (LLM tracing & evals) for a sovereign Data & AI Observability stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
