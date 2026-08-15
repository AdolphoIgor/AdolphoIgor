# Adolpho Igor Benazzi Rodrigues, M.Sc.
### AI Systems Architect & MLOps Engineer

Senior AI Systems Architect and MLOps Engineer with a Master's Degree in Technology and over 27 years of hands-on systems engineering experience. Specialized in high-performance Python architectures (Cython, Numba, C/C++ native extensions, AsyncIO), distributed data processing, and enterprise Continuous Training (CT) / LLMOps frameworks for Small Language Models (SLMs).

Currently architecting AI investigation platforms for the Brazilian Federal Police (DPF) utilizing MCP (Model Context Protocol) servers, RAG, Graph Databases (Neo4j), and multi-agent workflows. 

---

## The ACTF Ecosystem

The **Automated Continuous Training Framework (ACTF)** is an enterprise reference architecture and implementation designed to automate domain-specific SLM fine-tuning while enforcing zero-tolerance hallucination gatekeeping and compute efficiency.

* **[ACTF Guide (Architecture Specification)](https://github.com/AdolphoIgor/actf-guide)**
  * Comprehensive enterprise specification covering Medallion Data Lakes (Bronze/Silver/Gold), distributed data ingestion, continuous parameter-efficient fine-tuning (PEFT), and automated LLM-as-a-Judge validation loops.
* **[ACTF Core (Production Reference Implementation)](https://github.com/AdolphoIgor/actf-core)**
  * Full-lifecycle continuous training pipeline: Apache Airflow ingests schema-validated synthetic regulatory data into PostgreSQL; Ray Data handles distributed chunking; Axolotl executes CPU/GPU-constrained QLoRA fine-tuning on Qwen2.5; Promptfoo enforces binary evaluation gatekeeping before model registration in MLflow.

---

## Key Performance & Architecture Impacts

* **90% Batch Execution Speedup:** Re-engineered mission-critical overnight SQL and transactional batch jobs at SICOOB Credit Union Bank, reducing processing time from 8 hours down to 45 minutes.
* **65% Operational Cost Reduction:** Engineered an automated data extraction and tracking ETL for SEF/DF, saving R$ 3.53 Million in operational and postage costs in Year 1.
* **Zero-Hallucination Automated Gatekeeping:** Implemented strict boolean LLM-as-a-Judge evaluation gates in ACTF, preventing ungrounded model artifacts from reaching production registries.
* **Low-Latency Native Acceleration:** Built high-throughput data processing engines leveraging Cython, Numba, and C extensions to bypass Python's GIL and maximize multi-threaded CPU throughput.

---

## Technical Matrix

| Domain | Technologies & Frameworks |
| :--- | :--- |
| **MLOps & Orchestration** | Apache Airflow, Ray Data, MLflow Model Registry, Axolotl, DVC, Weights & Biases |
| **Generative AI & LLMOps** | QLoRA, PEFT, PyTorch, Hugging Face Transformers, Qwen2.5, LangChain, LangGraph, MCP Servers |
| **High-Performance Python** | Python 3.12+, Cython, Numba (JIT), C/C++ Extensions, AsyncIO, Multiprocessing |
| **Data Engineering & DBs** | PostgreSQL, Apache Spark, Redis, Kafka, Neo4j (Graph), ElasticSearch (Vector), MinIO/S3 |
| **Evaluation & Quality** | Promptfoo (LLM-as-a-Judge), Gemini API (Synthetic Data), Unit & Integration Testing Suites |
| **Enterprise Architecture** | FastAPI, Django, Java (SE/EE), Docker, Kubernetes, OpenShift, Jenkins CI/CD |

---

## Education & Formal Credentials

* **Master's Degree in Technology (Software & Open Source Systems)** — Universidade Catolica de Brasilia (UCB)
* **Bachelor of Technology (BTech) in Information Systems** — FACNET
* **Specialized AI Credentials:** DeepLearning.AI (LLMOps, Fine-Tuning LLMs, LangGraph, GenAI Evaluation) | LangChain Academy (LangChain Python) | IBM (Applied Data Science, Deep Learning with GPUs, Big Data Foundations)

---

## Professional Inquiries & Availability

* **Target Roles:** Principal AI Engineer, Staff MLOps Engineer, AI Systems Architect
* **Engagement:** Full-time Remote (US / Canada / Global via W-8BEN or EOR) | Senior Enterprise Roles (Brazil)
* **Timezone:** UTC-3 (Full daily overlap with US East Coast and Central working hours)
* **LinkedIn:** [linkedin.com/in/adolpho-igor-benazzi-rodrigues-984a763a](https://www.linkedin.com/in/adolpho-igor-benazzi-rodrigues-984a763a/)
* **Email:** adolpho.igor@gmail.com
