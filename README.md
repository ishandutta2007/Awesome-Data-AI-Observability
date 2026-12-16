![Awesome Data & AI Observability](./assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Data-AI-Observability/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Data & AI Observability

**Curated List of Top Data & AI Observability SaaS Platforms and Open-Source GitHub Projects**  
*Focused on Data Quality Monitoring, Pipeline Lineage & Freshness, ML Drift Detection, LLM Traceability, RAG Evaluation & AI Guardrails*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Observability** and **AI / LLM Observability**. These tools continuously monitor data freshness, volume, schema drift, and column-level lineage across modern data stacks—while simultaneously tracking ML feature drift, embedding shifts, RAG hallucination rates, token latency, and LLM guardrails in production AI systems.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites or repositories.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The combined **Data & AI Observability** market is estimated at **$4.9B–$6.8B in 2026** (with Data Observability at ~$3.1B–$3.5B growing ~11–12% CAGR and AI/LLM Observability at ~$1.8B–$3.3B growing ~22%+ CAGR). **Data Observability** is **moderately fragmented** and actively consolidating around cloud data platforms, whereas **AI Observability** remains **highly fragmented** across specialized LLM tracing, eval, and guardrail startups—though rapid M&A (e.g., Dynatrace/Arize AI, Boomi/Elementary, Datadog/Metaplane) is steadily shifting both segments toward unified enterprise observability suites.

---

## ☁️ SaaS / Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub_Stars (descending):

- **[Langfuse](https://github.com/langfuse/langfuse)** [![GitHub_Stars](https://img.shields.io/github/stars/langfuse/langfuse?style=social&color=white)](https://github.com/langfuse/langfuse/stargazers)  
  Leading open-source LLM engineering and observability platform offering nested agent/chain traces, prompt management, cost/latency analytics, and LLM-as-a-judge evaluation.

- **[MLflow (Tracing & Evaluate)](https://github.com/mlflow/mlflow)** [![GitHub_Stars](https://img.shields.io/github/stars/mlflow/mlflow?style=social&color=white)](https://github.com/mlflow/mlflow/stargazers)  
  Unified open-source ML/GenAI platform for model registry, end-to-end LLM trace spans, prompt evaluation, and experiment comparison.

- **[Opik (Comet)](https://github.com/comet-ml/opik)** [![GitHub_Stars](https://img.shields.io/github/stars/comet-ml/opik?style=social&color=white)](https://github.com/comet-ml/opik/stargazers)  
  Open-source LLM evaluation and observability platform built for logging high-volume agent traces, running dataset experiments, and scoring hallucination/moderation metrics.

- **[DeepEval](https://github.com/confident-ai/deepeval)** [![GitHub_Stars](https://img.shields.io/github/stars/confident-ai/deepeval?style=social&color=white)](https://github.com/confident-ai/deepeval/stargazers)  
  Open-source LLM evaluation framework providing unit-test-style metrics for faithfulness, hallucination, contextual relevancy, and red-teaming.

- **[Ragas](https://github.com/explodinggradients/ragas)** [![GitHub_Stars](https://img.shields.io/github/stars/explodinggradients/ragas?style=social&color=white)](https://github.com/explodinggradients/ragas/stargazers)  
  Popular open-source framework for evaluating Retrieval-Augmented Generation (RAG) pipelines across context recall, precision, and answer faithfulness.

- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** [![GitHub_Stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Enterprise open-source metadata, data quality, and lineage platform featuring built-in data profilers, column-level lineage graphs, and freshness/schema incident alerts.

- **[YData Profiling](https://github.com/ydataai/ydata-profiling)** [![GitHub_Stars](https://img.shields.io/github/stars/ydataai/ydata-profiling?style=social&color=white)](https://github.com/ydataai/ydata-profiling/stargazers)  
  Standard open-source exploratory data analysis (EDA) and automated data quality profiling toolkit generating rich statistical HTML/JSON reports in one line of Python.

- **[DataHub](https://github.com/datahub-project/datahub)** [![GitHub_Stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Extensible open-source metadata platform for data discovery, column-level lineage, data quality assertions, and governance across modern data stacks.

- **[Arize Phoenix](https://github.com/Arize-ai/phoenix)** [![GitHub_Stars](https://img.shields.io/github/stars/Arize-ai/phoenix?style=social&color=white)](https://github.com/Arize-ai/phoenix/stargazers)  
  Open-source AI observability and evaluation platform built on OpenTelemetry (`OpenInference`) for tracing LLM agents, debugging RAG retrieval, and running automated evals.

- **[Great Expectations (GX Core)](https://github.com/great-expectations/great_expectations)** [![GitHub_Stars](https://img.shields.io/github/stars/great-expectations/great_expectations?style=social&color=white)](https://github.com/great-expectations/great_expectations/stargazers)  
  Widely adopted open-source Python framework for defining, validating, and documenting data quality assertions ("Expectations") across pandas, Spark, and SQL warehouses.

- **[Evidently AI](https://github.com/evidentlyai/evidently)** [![GitHub_Stars](https://img.shields.io/github/stars/evidentlyai/evidently?style=social&color=white)](https://github.com/evidentlyai/evidently/stargazers)  
  Open-source ML and LLM observability toolkit generating interactive reports and test suites for data drift, target drift, regression/classification quality, and text/RAG evaluation.

- **[OpenLLMetry (Traceloop)](https://github.com/traceloop/openllmetry)** [![GitHub_Stars](https://img.shields.io/github/stars/traceloop/openllmetry?style=social&color=white)](https://github.com/traceloop/openllmetry/stargazers)  
  Open-source set of OpenTelemetry extensions providing zero-code instrumentation for OpenAI, Anthropic, LangChain, LlamaIndex, and vector databases.

- **[Helicone](https://github.com/Helicone/helicone)** [![GitHub_Stars](https://img.shields.io/github/stars/Helicone/helicone?style=social&color=white)](https://github.com/Helicone/helicone/stargazers)  
  Open-source LLM observability and AI gateway for logging requests, tracking token/cost usage, caching responses, and debugging agent latency.

- **[Pandera](https://github.com/unionai-oss/pandera)** [![GitHub_Stars](https://img.shields.io/github/stars/unionai-oss/pandera?style=social&color=white)](https://github.com/unionai-oss/pandera/stargazers)  
  Expressive, type-safe runtime schema and statistical validation library for pandas, Polars, and PySpark DataFrames.

- **[OpenLIT](https://github.com/openlit/openlit)** [![GitHub_Stars](https://img.shields.io/github/stars/openlit/openlit?style=social&color=white)](https://github.com/openlit/openlit/stargazers)  
  OpenTelemetry-native GenAI and LLM observability platform with one-line instrumentation for LLMs, vector DBs, and GPU monitoring.

- **[whylogs (WhyLabs)](https://github.com/whylabs/whylogs)** [![GitHub_Stars](https://img.shields.io/github/stars/whylabs/whylogs?style=social&color=white)](https://github.com/whylabs/whylogs/stargazers)  
  Lightweight, zero-configuration open-source statistical profiling library generating mergeable data profiles to detect drift in streaming and batch ML pipelines.

- **[OpenLineage](https://github.com/OpenLineage/OpenLineage)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenLineage/OpenLineage?style=social&color=white)](https://github.com/OpenLineage/OpenLineage/stargazers)  
  CNCF/LF AI & Data open standard for collecting and analyzing operational metadata and dataset/column lineage across Airflow, Spark, dbt, Flink, and Dagster.

- **[Alibi Detect (Seldon)](https://github.com/SeldonIO/alibi-detect)** [![GitHub_Stars](https://img.shields.io/github/stars/SeldonIO/alibi-detect?style=social&color=white)](https://github.com/SeldonIO/alibi-detect/stargazers)  
  Open-source Python library focused on outlier, adversarial, and drift detection across tabular, image, text, and time-series machine learning workloads.

- **[Soda Core](https://github.com/sodadata/soda-core)** [![GitHub_Stars](https://img.shields.io/github/stars/sodadata/soda-core?style=social&color=white)](https://github.com/sodadata/soda-core/stargazers)  
  Open-source Python library and CLI using human-readable YAML (`SodaCL`) to run automated data quality checks, schema validations, and freshness rules across SQL engines.

- **[Elementary (dbt Package & CLI)](https://github.com/elementary-data/elementary)** [![GitHub_Stars](https://img.shields.io/github/stars/elementary-data/elementary?style=social&color=white)](https://github.com/elementary-data/elementary/stargazers)  
  Open-source dbt-native data observability toolkit capturing dbt artifacts, running statistical volume/freshness/distribution anomaly tests, and generating HTML/Slack reports.

- **[Marquez](https://github.com/MarquezProject/marquez)** [![GitHub_Stars](https://img.shields.io/github/stars/MarquezProject/marquez?style=social&color=white)](https://github.com/MarquezProject/marquez/stargazers)  
  Reference open-source metadata server and UI for OpenLineage providing real-time lineage graph exploration, job run history, and dataset schema evolution tracking.

- **[NannyML](https://github.com/NannyML/nannyml)** [![GitHub_Stars](https://img.shields.io/github/stars/NannyML/nannyml?style=social&color=white)](https://github.com/NannyML/nannyml/stargazers)  
  Open-source Python library specializing in post-deployment ML performance estimation (`CBPE` / `DLE`) when ground-truth labels are delayed or unavailable.

- **[PyDeequ (AWS)](https://github.com/awslabs/python-deequ)** [![GitHub_Stars](https://img.shields.io/github/stars/awslabs/python-deequ?style=social&color=white)](https://github.com/awslabs/python-deequ/stargazers)  
  Open-source Python/Apache Spark library built by AWS for running scalable unit tests, constraint verification, and anomaly detection on billion-row data lake tables.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Data-AI-Observability&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Data-AI-Observability&type=date&legend=top-left)

---

## 💖 Support

Thank you for visiting **Awesome Data & AI Observability**! 🙏  
If you find this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools
- 📢 **Sharing** it with your data & AI engineering community

☕ **Buy me a coffee / Sponsor:** [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Pricing, valuations, and Stars_Counts are based on publicly available data and may change over time.
