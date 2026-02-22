# Medical Exams Data Mart — ETL Pipeline

An ETL pipeline built with **Pentaho Data Integration (PDI 7 / Kettle)** that extracts data from a medical exams OLTP system and loads it into a **PostgreSQL Data Mart** following a Star Schema dimensional model.

## What it does

Extracts clinical data about medical exam requests, patients, physicians and health plans, transforms and cleans it, then loads it into a structured Data Mart optimised for analytical queries and reporting.

## Star Schema

```
                    ┌─────────────────┐
                    │   ft_requests   │  ← Fact Table
                    │  (exam orders)  │
                    └────────┬────────┘
           ┌─────────────────┼──────────────────┐
           │                 │                  │
    ┌──────▼──────┐   ┌──────▼──────┐   ┌──────▼──────┐
    │  dim_exam   │   │ dim_customer│   │dim_physician │
    └─────────────┘   └──────┬──────┘   └─────────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
       ┌──────▼──────┐ ┌────▼────┐ ┌──────▼──────┐
       │dim_customer │ │dim_date │ │dim_healthPlan│
       │    Det      │ └─────────┘ └─────────────┘
       └─────────────┘
```

## Project Structure

```
medexams-datamart-etl/
├── healthcare/                    # Main Data Mart ETL
│   ├── job_load_dims.kjb          # Orchestration job: load all dimensions
│   ├── job_load_datamart.kjb      # Orchestration job: full data mart load
│   ├── Load_dim_customer.ktr      # Customer dimension transformation
│   ├── Load_dim_customerDet.ktr   # Customer detail dimension
│   ├── Load_dim_date.ktr          # Date dimension
│   ├── Load_DimDate.ktr           # Date dimension (alternate version)
│   ├── Load_dim_exam.ktr          # Medical exam dimension
│   ├── Load_dim_healthPlan.ktr    # Health plan dimension
│   ├── Load_dim_physician.ktr     # Physician dimension
│   └── Load_ft_requests.ktr       # Fact table: exam requests
│
└── chinook-exercises/             # ETL exercises using Chinook sample DB
    ├── Load_Customers_aula.ktr
    ├── Load_Employees_aula.ktr
    ├── Load_Invoices_aula.ktr
    └── Load_Tracks_aula.ktr
```

## Tech Stack

- **Pentaho Data Integration 7 (PDI / Kettle)** — ETL engine
- **PostgreSQL** — Target Data Mart database (`medexamsdm`)
- **Star Schema** — Dimensional modelling (Kimball methodology)
- **ETL orchestration** — Jobs chaining multiple transformations

## Target Database

- **Host:** localhost
- **Port:** 5432 (PostgreSQL)
- **Database:** `medexamsdm`

## How to Run

1. Install [Pentaho Data Integration 7 (Community Edition)](https://pentaho.com/pentaho-community-edition/)
2. Set up a PostgreSQL database named `medexamsdm`
3. Open Spoon (the PDI GUI tool)
4. Configure the `MedExamsDM` database connection to your PostgreSQL instance
5. Run `healthcare/job_load_dims.kjb` — loads all dimension tables
6. Run `healthcare/job_load_datamart.kjb` — loads the fact table

## Concepts Demonstrated

- **Dimensional modelling** — Star schema design with fact and dimension tables
- **ETL pipeline design** — Separation of extraction, transformation and load steps
- **Job orchestration** — Chaining transformations into executable jobs
- **PostgreSQL integration** — Native JDBC connection to PostgreSQL
- **Data mart for analytics** — Optimised structure for BI and reporting queries
