<div align="center">

# FATIMA OULAD EL AYACHI

### DATA ENGINEERING · AI ENGINEERING · MLOps

**Engineering data systems. Building intelligent applications.**

[LinkedIn](YOUR_LINKEDIN_URL) · [GitHub](https://github.com/FatimaAyachi)

</div>

---

## 01. About

Master's student in **Sciences et Ingénierie des Données (SID)**, interested in the engineering foundations of modern data systems and intelligent applications.

My interests focus on:

- Designing and developing data pipelines.
- Distributed data processing and data warehousing.
- Building AI-powered applications.
- Exploring cloud infrastructure and MLOps.
- Technical research and practical experimentation.

## 02. Engineering Focus

| Domain | Areas of interest |
|---|---|
| Data Engineering | ETL, Batch Processing, Data Warehousing |
| Big Data | Distributed Systems, Hadoop, Spark |
| AI Engineering | RAG, LLM Applications, Semantic Search |
| MLOps & Cloud | Docker, Linux, Deployment, Automation |

## 03. Selected Projects

### 01 — Big Data Batch E-Commerce Pipeline

**From raw data to analytical insights.**

An end-to-end batch pipeline for ingesting, processing, storing and analyzing e-commerce data.

**Technologies**

`Apache NiFi` `HDFS` `Apache Spark` `PySpark` `Apache Hive` `Apache Airflow` `Docker`

**Engineering highlights**
- Multi-source ingestion using CSV, JSON and REST API.
- Distributed data storage with HDFS.
- Data cleaning and transformation using PySpark.
- Broadcast joins with dimension tables.
- Parquet storage optimization.
- Hive external tables and analytical SQL queries.
- Airflow orchestration through a five-task DAG.

**Architecture**

```mermaid
flowchart TD
    A["CSV / JSON / REST API"] --> B["Apache NiFi"]
    B --> C["HDFS - Raw"]
    C --> D["Apache Spark / PySpark"]
    D --> E["HDFS - Processed / Parquet"]
    E --> F["Apache Hive"]
    G["Apache Airflow"] -. "Orchestration" .-> D
    G -.-> E
    G -.-> F
```

*Note: NiFi ingestion is performed manually and independently of the Airflow DAG.*

### 02 — NEXUS AI

**Multi-Document Research Assistant**

A Retrieval-Augmented Generation (RAG) application designed to help users search and retrieve information from multiple PDF documents.

**Technologies**

`Python` `Streamlit` `ChromaDB` `Sentence Transformers` `CrossEncoder` `Groq`

**Key components**
- PDF document processing and chunking.
- Semantic embeddings and vector retrieval.
- ChromaDB vector storage.
- CrossEncoder reranking.
- Context-aware question answering.

### 03 — FIRE-RISK-MOROCCO

**Geospatial Environmental Data Analysis**

A geospatial project exploring wildfire activity patterns in Morocco using satellite-based fire observations.

**Technologies**

`Python` `Pandas` `Scikit-learn` `VIIRS` `NASA FIRMS`

**Focus**
- Satellite fire data processing.
- Spatial grid analysis.
- Clustering and environmental data exploration.

## 04. Technology Stack

**Programming & Data**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square)

**Big Data & Data Engineering**

![Apache Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Hadoop](https://img.shields.io/badge/Hadoop-66CCFF?style=flat-square&logo=apachehadoop&logoColor=black)
![Hive](https://img.shields.io/badge/Apache_Hive-FDEE21?style=flat-square&logo=apachehive&logoColor=black)
![NiFi](https://img.shields.io/badge/Apache_NiFi-728E9B?style=flat-square)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)

**AI & Machine Learning**

![RAG](https://img.shields.io/badge/RAG-00897B?style=flat-square)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FC521F?style=flat-square)
![Sentence Transformers](https://img.shields.io/badge/Sentence_Transformers-FFD21E?style=flat-square)

**Tools & Infrastructure**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white)

## 05. Engineering Principles

```python
class EngineeringMindset:
    principles = [
        "Understand before implementing",
        "Build before claiming",
        "Measure before optimizing",
        "Research continuously",
        "Engineer for reliability"
    ]

    direction = [
        "Data Engineering",
        "AI Engineering",
        "MLOps"
    ]
```

---

<div align="center">

**BUILD · EXPERIMENT · ENGINEER**

*Understanding systems is the first step toward building better ones.*

</div>
