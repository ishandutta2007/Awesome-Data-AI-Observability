# Awesome-Data-AI-Observability

## Top Data & AI Observability Ecosystem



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

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[IBM Databand](https://ibm.com)** | Continuous data pipeline observability platform catching broken Airflow, Spark, dbt, and warehouse jobs early through metadata telemetry and SLA alerting. | Starts at **$450/month** (Essentials tier covering initial Resource Units/monitored pipelines) | **30-day free trial** for data observability & integration features | **~$240B–$255B** market cap (~$67.5B–$70B annual revenue) |
| **[Databricks Lakehouse Monitoring & AI Observability](https://databricks.com)** | Unified data and ML/LLM monitoring built directly into the Databricks Data Intelligence Platform, tracking table quality, statistical drift, and Unity Catalog lineage. | Starts at **$0.15/DBU** (Jobs Classic; Serverless SQL $0.22–$0.70/DBU; Lakehouse Monitoring applies a 2x serverless DBU multiplier) | **14- to 28-day free trial** on pay-as-you-go tiers (underlying cloud VM costs apply) + limited *Community Edition* | **$190B** valuation ($7B+ annual revenue run-rate) |
| **[Monte Carlo](https://montecarlodata.com)** | Enterprise Data + AI Observability platform providing automated anomaly detection across freshness, volume, schema, distribution, and end-to-end field-level lineage. | Starts at **~$25,000–$50,000/year** (credit-based consumption; mid-market $60K–$120K+/yr) | **14- to 28-day guided POC** on a controlled subset of tables (no self-serve free tier) | **$1.6B** valuation ($200M+ raised) |
| **[Arize AI (Arize AX)](https://arize.com)** | Full-lifecycle AI observability and LLM evaluation platform uniting embedding drift visualization, agent trace debugging, prompt experimentation, and root-cause analysis. | Starts at **$50/month** (AX Pro: 50K trace spans/mo, 10 GB storage, 30-day retention) | **Free forever (AX Free):** 25,000 trace spans/mo, 1 GB ingestion/mo, 15-day retention, unlimited users | **$915M** acquisition valuation by Dynatrace (~$27M–$45M est. ARR) |
| **[Acceldata](https://acceldata.io)** | Enterprise Data Observability Cloud uniting compute/spend intelligence, multi-pipeline data reliability, schema reconciliation, and vector/AI data readiness. | Starts at **$5,000–$10,000/year** (modular AWS Marketplace base tiers; full enterprise $100K+/yr) | **30-day free trial** for select Cost Optimization / Data Observability tiers | **~$350M–$360M** est. valuation (~$45M est. ARR) |
| **[Bigeye](https://bigeye.com)** | Enterprise data observability platform combining automated ML-tuned data quality thresholds, root-cause lineage, and pipeline reliability monitoring across hybrid warehouses. | Starts at **$25,000+/year** (custom enterprise subscription via sales/AWS Marketplace) | **Guided POC** tailored to your data stack (no self-serve free trial or free tier) | **~$180M** Series B valuation (~$7.2M est. ARR) |
| **[Fiddler AI](https://fiddler.ai)** | Enterprise AI Observability and Guardrails platform delivering real-time model performance monitoring, explainable AI (XAI), fairness auditing, and LLM safety protection. | Starts at **$0.002/trace** (Developer Plan; Enterprise via custom quote) | **Free forever tier** with core real-time guardrails (hallucination, toxicity, PII/PHI, prompt injection) | **~$125M–$250M+** est. valuation (~$1M–$31M est. revenue) |
| **[Elementary Cloud](https://elementary-data.com)** | dbt-native data observability platform providing automated anomaly detection, test result visualization, column lineage, and Slack/Teams incident routing. | Starts at **$650/month** (historical Starter tier; Essentials $1,600/mo; AWS Marketplace enterprise ~$120K/yr) | **30-day free trial** with Essentials/Scale-level features (no ongoing cloud free tier; Apache 2.0 OSS CLI available) | **~$40M–$45M** acquisition valuation by Boomi (~$3.4M–$4.3M est. ARR) |
| **[WhyLabs](https://whylabs.ai)** | Privacy-preserving AI and data observability platform powered by `whylogs` statistical profiling to detect data drift, model degradation, and LLM prompt injection/toxicity. | Starts at **$125/month** (Expert Plan: 5 users, 10 projects, 100M predictions/mo) | **Free forever (Starter):** 200 features/project, 5 segments/project, 10M predictions/mo, daily monitoring | **~$40M** Series A valuation (~$10M–$22M est. revenue) |
| **[Soda Cloud](https://soda.io)** | Collaborative data quality and observability platform pairing declarative SodaCL checks with machine-learning anomaly detection and self-service incident workflows. | Starts at **$750/month** (Team Plan, ~$9,000/yr, unlimited users, SPU-based) | **Free forever:** up to 3 production datasets, pipeline testing & alerting + **14-day free trial** for paid tiers | **$27.9M** total funding (private valuation undisclosed) |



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
