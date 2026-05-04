<div align="center">

# Hemanth Baradwaj Kosuri

**Data Engineer · AWS · Apache Spark · Kafka · Healthcare & Pharma Data**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hemanth-kosuri-dataengineer/)
[![Gmail](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:hemanthba922@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/HemanthK426)

*Connecticut, USA · Open to new opportunities*

<img src="https://komarev.com/ghpvc/?username=HemanthK426&label=Profile%20views&color=0e75b6&style=flat" alt="profile views" />

</div>

---

## About Me

I'm a Data Engineer with **4+ years** of experience building production-grade data platforms that actually move the needle — not just pipelines that run, but systems that power regulatory decisions, operational dashboards, and real-time clinical monitoring at enterprise scale.

Currently at **Amgen**, I design and operate data infrastructure that processes **10–12 TB/day** of clinical and manufacturing data. Before that I built large-scale ETL systems at Cognizant across multiple enterprise domains. I specialize in the full data engineering stack: batch and streaming pipelines, cloud-native data lakes, dimensional modeling, and data quality frameworks in regulated (HIPAA/GxP) environments.

I care about **data reliability** as much as data volume. A pipeline that delivers wrong data fast is worse than no pipeline at all.


---

## Tech Stack

**Cloud & Platforms**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![S3](https://img.shields.io/badge/S3-569A31?style=flat-square&logo=amazons3&logoColor=white)
![Glue](https://img.shields.io/badge/AWS_Glue-FF9900?style=flat-square&logo=amazonaws&logoColor=white)
![Redshift](https://img.shields.io/badge/Redshift-8C4FFF?style=flat-square&logo=amazonredshift&logoColor=white)
![EMR](https://img.shields.io/badge/EMR-FF9900?style=flat-square&logo=amazonaws&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![Azure](https://img.shields.io/badge/Azure_Data_Factory-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)

**Processing & Streaming**

![Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta_Lake-00ADD8?style=flat-square&logo=delta&logoColor=white)
![Airflow](https://img.shields.io/badge/Apache_Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)

**Languages & Tools**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

## Featured Projects

### 🏥 [Healthcare Data Lakehouse — Medallion Architecture](https://github.com/HemanthK426/Healthcare-Lakehouse-Medallion-Architecture-)

End-to-end data pipeline for healthcare patient and claims data using the Bronze/Silver/Gold lakehouse pattern.

**What it does:** Ingests raw patient data → cleans and validates in Silver layer → produces aggregated Gold datasets for readmission analysis, claims cost tracking, and hospital performance metrics.

**Stack:** `PySpark` · `Delta Lake` · `AWS S3` · `Apache Airflow` · `Python`

**Key engineering decisions:**
- Schema enforcement and evolution handled via Delta Lake
- Incremental processing with partitioned storage to minimize full-load overhead
- Reusable ETL pipeline modules with data quality checks at each layer

---

### 🔄 [CDC-Based Incremental Data Pipeline](https://github.com/HemanthK426/CDC-Based-Incremental-Data-Pipeline)

Change Data Capture pipeline for real-time incremental data sync from operational databases into a data lake.

**What it does:** Listens to database change events → processes inserts/updates/deletes via Kafka → applies changes incrementally to the data lake without costly full reloads.

**Stack:** `Apache Kafka` · `PySpark Structured Streaming` · `Delta Lake` · `Python`

**Key engineering decisions:**
- CDC pattern eliminates full-load overhead on large operational databases
- Exactly-once processing semantics to prevent duplicate records
- Low-latency data freshness for near-real-time downstream consumption

---

### 🤖 [End-to-End AI Data Platform — Spark + Delta Lake + Kafka + RAG](https://github.com/HemanthK426/End-to-End-AI-Data-Platform-Spark-Deltalake-Kafka-RAG-)

AI-powered data platform that layers Retrieval-Augmented Generation (RAG) on top of production-grade streaming data infrastructure.

**What it does:** Ingests live data streams via Kafka → stores and versions in Delta Lake → enables intelligent natural language querying via a RAG layer over structured data.

**Stack:** `Apache Spark` · `Delta Lake` · `Apache Kafka` · `Python` · `RAG`

**Key engineering decisions:**
- Demonstrates AI/ML engineering on top of real data infrastructure — not toy datasets
- Delta Lake versioning enables reproducible snapshots for model training and retrieval
- Decoupled architecture: data platform and AI layer are independently scalable

---

## What I'm Working On

- Passing **AWS Certified Data Engineer – Associate** (Q2 2026)
- Passing **Snowflake SnowPro Core** (Q2 2026)
- Writing about real-world data engineering patterns — lessons from building at Amgen scale

---

## Numbers That Matter

| Metric | Scale |
|--------|-------|
| Daily data processed | 10–12 TB/day |
| Streaming throughput | 1M–2M events/hour |
| End-to-end latency | < 5 seconds |
| Pipelines monitored | 100+ |
| Datasets governed | 500+ |
| Pipeline uptime | 99.9% |
| Deployment time reduced | 2–3 days → <6 hours |

---

## 📈 GitHub Stats & Activity

<p align="center">
  <img height="180em" src="https://github-readme-stats.vercel.app/api?username=HemanthK426&show_icons=true&theme=radical&count_private=true&hide_border=true" />
  <img height="180em" src="https://github-readme-streak-stats.herokuapp.com/?user=HemanthK426&theme=radical&hide_border=true" />
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=HemanthK426&layout=compact&theme=radical&hide_border=true" />
</p>

---

## Let's Connect

If you're building serious data infrastructure — especially in healthcare, pharma, or regulated domains — I'd love to talk.

📧 [hemanthba922@gmail.com](mailto:hemanthba922@gmail.com)  
💼 [linkedin.com/in/hemanth-kosuri-dataengineer](https://www.linkedin.com/in/hemanth-kosuri-dataengineer/)

---

<div align="center">
  <sub>Built with <strong>real pipelines</strong>, not tutorials.</sub>
</div>
