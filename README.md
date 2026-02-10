
# **Apache Airflow ETL Project (Astronomer Runtime)**

## Overview

This project demonstrates an **end-to-end ETL workflow built using Apache Airflow** and managed with the **Astronomer CLI**. It showcases how to orchestrate data pipelines using Airflow DAGs, containerized with Docker, and executed in a local development environment.

The project follows **data engineering best practices**, including task orchestration, API-based data extraction, and modular pipeline design.

---

## Project Structure

```
.
├── dags/
│   └── example_astronauts.py
├── include/
├── plugins/
├── Dockerfile
├── requirements.txt
├── packages.txt
├── airflow_settings.yaml
└── README.md
```

### Key Components

* **dags/**
  Contains Apache Airflow DAG definitions.

  * `example_astronauts.py`: Implements a simple ETL pipeline that retrieves real-time astronaut data from the Open Notify API and processes it using the Airflow TaskFlow API with dynamic task mapping.

* **Dockerfile**
  Uses the versioned Astronomer Runtime image to provide a production-like Airflow environment.

* **requirements.txt**
  Used to install Python dependencies required by the DAGs.

* **packages.txt**
  Allows installation of OS-level dependencies if required.

* **plugins/**
  Placeholder for custom or community Airflow plugins.

* **airflow_settings.yaml**
  Local configuration file for defining Airflow Connections, Variables, and Pools during development.

---

## Running the Project Locally

### Prerequisites

* Docker
* Astronomer CLI
* Python 3.x

### Start Airflow

```bash
astro dev start
```

This command launches four Docker containers:

* **Postgres** – Airflow metadata database
* **Webserver** – Airflow UI
* **Scheduler** – DAG scheduling and execution
* **Triggerer** – Handles deferred tasks

### Verify Containers

```bash
docker ps
```

### Access Airflow UI

* URL: [http://localhost:8080](http://localhost:8080)
* Username: `admin`
* Password: `admin`

### Database Access

* PostgreSQL available at: `localhost:5432/postgres`

---

## ETL Pipeline Description

* **Extract:** Fetches astronaut data from an external REST API
* **Transform:** Processes and structures the retrieved data using Python
* **Load:** Outputs results via dynamically mapped Airflow tasks (extendable to databases or data warehouses)

This pipeline demonstrates **event-driven orchestration**, modular task design, and scalability concepts used in real-world data platforms.

---

## Deployment

The project can be deployed to an Astronomer environment by pushing the code to an Astronomer Deployment.

Deployment instructions are available at:
[https://www.astronomer.io/docs/astro/deploy-code/](https://www.astronomer.io/docs/astro/deploy-code/)

---

## Use Case Relevance

This project is relevant for roles involving:

* Data Engineering
* ETL Pipeline Development
* Workflow Orchestration
* Apache Airflow
* Cloud-native data platforms

---

## Maintainer

Developed using the Astronomer CLI and Apache Airflow.
For CLI-related issues or enhancements, refer to Astronomer documentation or support channels.

---



Just tell me what you want next.
