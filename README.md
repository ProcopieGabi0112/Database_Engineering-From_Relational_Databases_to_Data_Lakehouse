# Database Engineering
### From Relational Databases to Data Lakehouse

<p align="center">
  <strong>A practical journey through modern database engineering and data architectures.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Database-Engineering-3956cc?style=for-the-badge" alt="Database Engineering"/>
  <img src="https://img.shields.io/badge/SQL-Development-2f855a?style=for-the-badge" alt="SQL Development"/>
  <img src="https://img.shields.io/badge/Data-Architecture-805ad5?style=for-the-badge" alt="Data Architecture"/>
  <img src="https://img.shields.io/badge/Status-In%20Progress-orange?style=for-the-badge" alt="Project Status"/>
</p>

---

## About This Repository

Welcome to the practical companion repository for **Database Engineering: From Relational Databases to Data Lakehouse**.

This project explores how modern data platforms are designed, implemented, documented, and evolved to support business requirements.

Starting from the fundamentals of database design, the repository follows a practical business case through multiple database technologies and data architectures.

The goal is to connect theoretical concepts with real-world engineering practices through SQL scripts, database diagrams, technical documentation, and implementation examples.

## What You Will Explore

| Area | Description |
|---|---|
| **Database Design** | Business requirements, conceptual, logical, and physical database design. |
| **Relational Databases** | Database implementation using Oracle, Microsoft SQL Server, and PostgreSQL. |
| **Database Architecture** | Schema organization, data structures, constraints, and database objects. |
| **Data Warehousing** | Dimensional modeling, facts, dimensions, and ETL/ELT processes. |
| **Data Lakes** | Raw data ingestion, storage formats, and data processing. |
| **Data Lakehouses** | Modern architectures combining data lake flexibility with warehouse capabilities. |
| **Database Documentation** | Data dictionaries, technical specifications, data lineage, and metadata. |

## Technology Stack

The project explores several database technologies and open-source tools.

### Relational Database Systems

- Oracle Database
- Microsoft SQL Server
- PostgreSQL

### Analytical Data Platforms

- PostgreSQL
- ClickHouse
- DuckDB

### Data Lake & Lakehouse Technologies

- Apache Spark
- Apache Iceberg
- Trino
- Parquet
- Object Storage

### Development & Documentation Tools

- SQL
- Python
- Docker
- Git
- GitHub
- diagrams.net

*The technologies used may vary depending on the practical implementation and the specific chapter.*

## Repository Structure

```text
├── 01-database-design/
│   ├── entity_relationship_diagram/
│   ├── conceputual_diagram/
│   └── logical_diagram/
│
├── 02-database-development/
│   ├── oracle/
│   ├── sql-server/
│   └── postgresql/
│
├── 03-datawarehouse-design/
│   ├── entity_relationship_diagram/
│   ├── conceputual_diagram/
│   └── logical_diagram/
│
├── 04-datawahouse-development/
│   ├── oracle/
│   ├── sql-server/
│   └── postgresql/
|
├── 05-datalake-design/
│   ├── entity_relationship_diagram/
│   ├── conceputual_diagram/
│   └── logical_diagram/
│
├── 06-datalake-development/
│   ├── entity_relationship_diagram/
│   ├── conceputual_diagram/
│   └── logical_diagram/
│
├── 07-datalakehouse-design/
│   ├── entity_relationship_diagram/
│   ├── conceputual_diagram/
│   └── logical_diagram/
│
├── 08-datalakehouse-development/
│   ├── entity_relationship_diagram/
│   ├── conceputual_diagram/
│   └── logical_diagram/
|
└── README.md
```

Each directory contains practical examples, implementation scripts, diagrams, and supporting documentation.

## Learning Path

The project follows a progressive approach to database engineering:

```text
Business Requirements
        |
        v
Database Design
        |
        v
Relational Databases (OLTP)
        |
        v
Analytical Databases (OLAP)
        |
        v
Data Warehouse
        |
        v
Data Lake
        |
        v
Data Lakehouse
```

Each stage builds upon the previous concepts while introducing new technologies, architectural decisions, and engineering challenges.

## Database Design & Diagrams

Database design is an essential part of this project.

The repository includes:

- Conceptual database diagrams.
- Entity-Relationship Diagrams (ERD).
- Logical database models.
- Physical database models.
- Database architecture diagrams.
- Data flow and integration diagrams.

Detailed diagrams are provided separately to preserve readability and allow readers to explore the complete database structures.

## Practical Implementations

A central business scenario is used to demonstrate how the same requirements can be implemented across different database technologies.

This approach makes it possible to compare:

- Database modeling approaches.
- SQL dialects and procedural extensions.
- Data types and constraints.
- Database objects and automation.
- Indexing and performance considerations.
- Security and access management.
- Data integration and analytical architectures.

## Getting Started

To explore the repository:

1. Clone the repository.
2. Navigate to the topic or database technology you want to explore.
3. Review the accompanying documentation and diagrams.
4. Execute the SQL scripts in the corresponding database environment.
5. Follow the practical examples and compare the implementations.

```bash
git clone <repository-url>
cd database-engineering
```

Specific setup instructions will be provided within the corresponding project directories.

## Who Is This Project For?

This repository is intended for:

- Students learning database engineering.
- Aspiring Database Administrators (DBAs).
- Database Developers.
- Data Engineers.
- Data Analysts.
- IT professionals interested in modern data architectures.

Whether you are learning relational database design or exploring modern analytical platforms, this project provides a practical foundation for understanding the evolution of data systems.

## Author

**Procopie Doru-Gabriel**

IT professional interested in database engineering, data management, and modern data architectures.

## Related Book

**Database Engineering: From Relational Databases to Data Lakehouse**

This repository serves as the practical companion to the book, providing implementation examples, SQL scripts, diagrams, and technical resources.

---

<p align="center">
  <strong>From Relational Databases to Modern Data Architectures.</strong>
  <br/>
  <em>Understand the data. Design the architecture. Engineer the solution.</em>
</p>

<p align="center">
  © Procopie Doru-Gabriel | TechPlatform Press
</p>
