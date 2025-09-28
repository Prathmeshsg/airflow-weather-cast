# 📘Study Guide: Building an End-to-End ETL Pipeline with Airflow and Astro

This repository provides a study guide for understanding and implementing an ETL (Extract, Transform, Load) pipeline using:

- Apache Airflow for workflow orchestration

- Astro (Astronomer.io) for managing Airflow environments

- Docker for containerized local development

- PostgreSQL as the target database

It includes short-answer quizzes, essay-style questions, and a glossary of key terms to reinforce your knowledge of data engineering concepts.

## 🚀 What You’ll Learn

- Core concepts of ETL pipelines and their role in data engineering

- How to use Apache Airflow DAGs to orchestrate tasks

- Setting up Astro CLI and Docker for local Airflow environments

- Using Airflow Hooks (HttpHook, PostgresHook) to interact with APIs and databases

- Configuring connections in the Airflow UI for APIs and databases

- Running and validating pipelines in PostgreSQL (with tools like DBeaver)

🧩 Repository Structure

```graphql
.
├── quizzes/                  # Short-answer questions with answer key
├── essays/                   # Essay-style questions for practice
├── glossary/                 # Glossary of key terms
├── dags/                     # Example Airflow DAGs (e.g., weather_etl_pipeline.py)
├── docker-compose.yml        # Local PostgreSQL + Airflow setup
└── README.md                 # This guide
```

## 📖 Short-Answer Quiz

Answer each in 2–3 sentences:

1. What is an ETL pipeline and what do its three components—Extract, Transform, and Load—represent?

2. What is the primary role of Apache Airflow in data engineering?

3. In Airflow, what is a DAG, and what do the terms Directed and Acyclic mean?

4. What is Astro (Astronomer.io), and how does it relate to Airflow?

5. What are Airflow Hooks, and which two were used in this project?

6. Describe the three main tasks in the weather_etl_pipeline DAG.

7. How was PostgreSQL managed locally, and why was docker-compose.yml necessary?

8. Which two Airflow connections were required for this pipeline, and what did they contain?

9. How was the loaded data verified in PostgreSQL?

10. What are the two primary Astro CLI commands to initialize and start a project?

👉 Full Answer Key is included here[./quizzes/answer_key.md]
.

## 📝 Essay Questions

For deeper understanding, write essay-style answers:

1. Lifecycle of a data science project and the role of ETL pipelines

2. Detailed explanation of DAGs in Airflow with the weather pipeline example

3. How Airflow, Astro, and Docker work together for reproducible environments

4. Step-by-step walkthrough of the ETL_weather.py DAG construction

5. Importance of configuration in pipeline execution and troubleshooting

## 📘 Glossary of Key Terms

A complete glossary is provided in glossary.md
.

Examples:

- DAG (Directed Acyclic Graph): Core workflow definition in Airflow.

- Hook: Standardized way in Airflow to connect to external systems.

- Astro CLI: Command-line tool for managing Airflow projects.

- ETL: Extract, Transform, Load data pipeline.

## ⚙️ Getting Started

1. Install Astro CLI: Installation Guide

2. Initialize Project

```bash
astro dev init
```

Start Local Environment

```bash
astro dev start
```

Access Airflow UI

Navigate to: http://localhost:8080

Default user/pass: admin / admin

Run the DAG

Enable weather_etl_pipeline in the Airflow UI

Monitor task execution

Verify Data in PostgreSQL

Connect via DBeaver or psql

Run:

```sql
SELECT * FROM weather_data;
```

## 📦 Tech Stack

- Python (Airflow DAGs)

- Apache Airflow

- Astro CLI

- Docker + docker-compose

- PostgreSQL

- Open-Meteo API (data source)

## 🎯 Who Is This For?

This repo is ideal for:

- Aspiring Data Engineers learning Airflow and ETL basics

- Students preparing for data engineering interviews

- Practitioners who want a quick, reproducible setup for Airflow + PostgreSQL

## 📜 License

This project is for educational purposes only. Feel free to fork, study, and practice.
