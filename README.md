DATA ENGINEERING
Complete Learning Roadmap & Skill Mastery Guide
Learning Duration: 12 Months
Daily Study Time: 4 Hours
Study Days: 6 Days Per Week
Career Direction: Technical Data Analyst → Analytics Engineer → Data Engineer
Primary Objective: Become technically qualified for junior-level Data Engineering and Analytics Engineering opportunities.

1. LEARNING OBJECTIVE
The goal of this curriculum is to develop the technical knowledge required to collect, process, transform, validate, store and deliver reliable data.
The learning process will focus on three professional capabilities:
Understanding databases and writing advanced SQL queries.
Building automated data processing and transformation systems using Python.
Developing reliable, tested and reproducible data pipelines.
The objective is not to learn as many technologies as possible. It is to become independently capable of solving real-world data problems.
Skill Mastery Levels
Level 1 — Critical Core
These subjects must be learned deeply. You must be able to write code independently, debug problems, explain technical decisions and implement solutions without following tutorials.
Level 2 — Working Knowledge
You must understand the technology, use it in real projects, configure it and troubleshoot common issues. Advanced internal knowledge is not initially required.
Level 3 — Advanced Knowledge
These subjects should be learned after building a strong foundation and completing practical projects.

2. CORE SKILLS — MUST MASTER DEEPLY
SKILL 01: SQL (Structured Query Language)
Priority: Critical Core
Learning Period: Months 1–6
SQL is one of the most important skills in Data Engineering. You must become highly proficient at querying, joining, analysing and transforming relational data.
Topics to Cover
A. SQL Fundamentals
SELECT
FROM
WHERE
ORDER BY
LIMIT
DISTINCT
Aliases
CASE WHEN
NULL handling
IN, BETWEEN, LIKE
AND, OR, NOT
B. SQL Aggregation
COUNT()
SUM()
AVG()
MIN()
MAX()
GROUP BY
HAVING
Conditional Aggregation
Aggregate Functions with NULL values
C. SQL Joins
INNER JOIN
LEFT JOIN
RIGHT JOIN
FULL OUTER JOIN
CROSS JOIN
Self Join
Multiple Table Joins
One-to-Many Relationships
Join Fan-out and Duplicate Rows
D. Subqueries and CTE
Nested Queries
Correlated Subqueries
Common Table Expressions
Multiple CTEs
Recursive CTE Fundamentals
E. Window Functions
ROW_NUMBER()
RANK()
DENSE_RANK()
LAG()
LEAD()
FIRST_VALUE()
LAST_VALUE()
PARTITION BY
ORDER BY inside Window Functions
Running Total
Moving Average
F. Advanced SQL
UNION and UNION ALL
EXISTS and NOT EXISTS
Date and Time Functions
String Functions
NULLIF and COALESCE
Deduplication
Conditional Aggregation
Data Reconciliation
Incremental Data Processing Queries
G. SQL Performance
Query Execution Plan
EXPLAIN
EXPLAIN ANALYZE
Index Usage
Query Optimisation
Filtering Before Joining
Avoiding Unnecessary Data Scans
What You Must Master
Complex JOIN operations.
GROUP BY and aggregation.
CTE and subqueries.
Window Functions.
NULL and duplicate handling.
Data Reconciliation.
Query Execution Plans.
Practical Projects
Monthly Sales Analysis.
Customer Purchase Analysis.
Inventory Movement Analysis.
Revenue and Refund Calculation.
Duplicate Transaction Detection.
Customer Retention Analysis.
Mastery Target
You must independently write 30–50 practical SQL queries using an unfamiliar dataset and explain why each query produces the expected result.
Learning Resources
PostgreSQL Official Tutorial: https://www.postgresql.org/docs/current/tutorial.html
SQLBolt: https://sqlbolt.com/
HackerRank SQL: https://www.hackerrank.com/domains/sql

SKILL 02: PYTHON PROGRAMMING
Priority: Critical Core
Learning Period: Months 1–5, continued throughout the year
Python is essential for Data Ingestion, Data Processing, API Integration, Automation and Pipeline Development.
Topics to Cover
A. Python Fundamentals
Variables
Data Types
Numbers and Strings
Conditions
For Loops
While Loops
Functions
Arguments and Return Values
Scope
List Comprehensions
B. Python Data Structures
Lists
Tuples
Dictionaries
Sets
Nested Lists
Nested Dictionaries
Iteration
Sorting
Filtering
Basic Algorithmic Complexity
C. Functions and OOP
Function Design
Reusable Functions
Lambda Functions
Classes and Objects
Constructors
Instance Methods
Inheritance
Composition Fundamentals
D. File Handling
Reading Files
Writing Files
CSV Processing
JSON Processing
Working with Large Files
File and Directory Management
Parquet Fundamentals
E. Error Handling
try
except
else
finally
Custom Exceptions
Error Logging
Retry Logic
Input Validation
F. Python Modules and Environment
Import System
Creating Modules
Package Structure
Virtual Environments
pip
requirements.txt
Environment Variables
Configuration Management
G. APIs and Data Ingestion
HTTP Fundamentals
GET and POST Requests
REST API
JSON Response
API Authentication
Pagination
Rate Limits
HTTP Status Codes
API Error Handling
H. Professional Python
Logging
Debugging
Type Hints
pytest
Unit Testing
Mocking Fundamentals
Code Organisation
Reusable Data Processing Modules
What You Must Master
Functions and Data Structures.
File Handling.
API Integration.
Exception Handling.
Logging.
Data Validation.
Reusable Programming.
Unit Testing.
Practical Projects
CSV Data Cleaner.
JSON Data Extractor.
REST API Data Collector.
Duplicate Record Detector.
Automated Data Validation Program.
Python-to-PostgreSQL Data Loader.
Mastery Target
Build an independent Python application that can extract data, validate records, clean information, handle errors and load the results into a database.
Learning Resources
Harvard CS50 Python: https://cs50.harvard.edu/python/
Python Official Tutorial: https://docs.python.org/3/tutorial/
Real Python: https://realpython.com/

SKILL 03: DATA MODELING
Priority: Critical Core
Learning Period: Months 3–6
Data Modeling explains how information should be organised, connected and stored for reliable analysis and processing.
Topics to Cover
A. Relational Modeling
Entities
Attributes
Relationships
Primary Keys
Foreign Keys
One-to-One Relationships
One-to-Many Relationships
Many-to-Many Relationships
Entity Relationship Diagrams
B. Database Normalisation
First Normal Form (1NF)
Second Normal Form (2NF)
Third Normal Form (3NF)
Database Redundancy
Data Integrity
C. Data Warehouse Modeling
Fact Tables
Dimension Tables
Star Schema
Snowflake Schema
Fact Table Grain
Surrogate Keys
Natural Keys
D. Historical Data
Historical Data Management
Slowly Changing Dimensions Type 1
Slowly Changing Dimensions Type 2
Effective Dates
Late-Arriving Data
What You Must Master
Relationships between tables.
Fact and Dimension Tables.
Star Schema.
Database Normalisation.
Fact Table Grain.
Historical Data Management.
Practical Project
Design a complete database model for a Retail Management System containing:
Customers
Products
Orders
Order Items
Inventory
Branches
Payments
Returns
Then create a separate analytical warehouse model.
Mastery Target
Given business requirements, independently design a relational database and transform its structure into an analytical star schema.
Learning Resources
Database Design Fundamentals.
PostgreSQL Documentation: https://www.postgresql.org/docs/
Kimball Group: https://www.kimballgroup.com/

SKILL 04: ETL / ELT AND DATA PIPELINE ENGINEERING
Priority: Critical Core
Learning Period: Months 5–9
This is a central Data Engineering competency. You must understand how data moves from one system to another and how to make that process reliable.
Topics to Cover
A. ETL / ELT Fundamentals
Extract
Transform
Load
ETL vs ELT
Source Systems
Destination Systems
Data Flow Architecture
B. Data Ingestion
CSV Ingestion
JSON Ingestion
REST API Ingestion
Database Extraction
Batch Ingestion
Full Data Loading
C. Incremental Processing
Incremental Loading
Watermarks
Timestamp-Based Extraction
Change Detection
Deduplication
Upserts
D. Data Reliability
Idempotency
Retry Mechanisms
Error Handling
Failure Recovery
Logging
Data Reconciliation
E. Advanced Fundamentals
Backfilling
Late-Arriving Data
Schema Evolution
Data Formats
Parquet
Compression
Batch vs Streaming Fundamentals
Change Data Capture Fundamentals
What You Must Master
Full Loading.
Incremental Loading.
Idempotency.
Deduplication.
Error Handling.
Backfilling.
Data Validation.
Practical Project
Build an Automated Data Integration System:
API / CSV → Python Ingestion → PostgreSQL → Transformation → Data Warehouse.
The system must support repeated execution, failed jobs, duplicate detection and data validation.
Mastery Target
Build a data pipeline that can run repeatedly without generating incorrect or duplicate records, recover from common failures and produce traceable logs.
Learning Resources
Designing Data-Intensive Applications: https://dataintensive.net/
Apache Airflow Documentation: https://airflow.apache.org/docs/

SKILL 05: DATABASE ENGINEERING
Priority: Critical Core
Primary Technology: PostgreSQL
Learning Period: Months 1–7
Topics to Cover
Database Architecture Fundamentals
Database and Schema Creation
Table Design
SQL Data Types
Primary and Foreign Keys
Constraints
Normalisation
Indexing
B-Tree Index Fundamentals
Composite Indexes
Transactions
ACID Properties
COMMIT and ROLLBACK
Isolation Level Fundamentals
Locks and Deadlocks Fundamentals
Views
Materialized Views
EXPLAIN ANALYZE
Query Plans
Backup and Restore
Database Permissions
Connection Management
What You Must Master
Relational Database Design.
Constraints and Relationships.
Transactions.
Indexing Fundamentals.
Query Optimisation.
Data Integrity.
Practical Project
Build a PostgreSQL-based Retail Database and optimise its Sales and Inventory queries.
Mastery Target
Independently design, populate, query, troubleshoot, optimise and recover a relational database.
Learning Resource
https://www.postgresql.org/docs/current/tutorial.html

3. TOOLS AND TECHNOLOGIES — PROFESSIONAL WORKING KNOWLEDGE
SKILL 06: PANDAS
Mastery: Working Knowledge
Learning Period: Months 3–5
Topics
Series
DataFrames
read_csv()
read_json()
to_csv()
Data Types
Missing Values
Duplicate Detection
Filtering
Sorting
merge()
concat()
groupby()
Aggregation
pivot_table()
Datetime Processing
Vectorised Operations
Chunk Processing
Practical Project
Clean a 100,000-row Sales dataset, combine it with Customer data and generate validated analytical results.
Mastery Target
Independently clean, combine, transform and export tabular data without relying on manual spreadsheet operations.
Resource: https://pandas.pydata.org/docs/getting_started/

SKILL 07: DBT
Mastery: Strong Working Knowledge / Critical for Analytics Engineering
Learning Period: Months 5–8
Topics
dbt Project Structure
Profiles and Configuration
Sources
ref()
source()
Staging Models
Intermediate Models
Mart Models
Materialisations
Views
Tables
Incremental Models
Generic Tests
Singular Tests
Data Documentation
Model Lineage
Jinja Fundamentals
Macros Fundamentals
Source Freshness
Practical Project
Transform raw retail data into tested Sales and Inventory data marts.
Mastery Target
Build, test, document and incrementally update an analytics transformation project.
Resource: https://docs.getdbt.com/

SKILL 08: BIGQUERY AND CLOUD DATA WAREHOUSING
Mastery: Working Knowledge
Learning Period: Months 6–9
Topics
Cloud Project Fundamentals
IAM and Permissions
Datasets
Tables
CSV / JSON Loading
SQL Queries
Partitioned Tables
Clustered Tables
Partition Pruning
Query Cost
Bytes Processed
Data Warehouse Architecture
Cloud Storage Fundamentals
Practical Project
Load PostgreSQL Retail Data into BigQuery and create partitioned analytical tables.
Mastery Target
Understand warehouse structure, perform data loading, execute analytical queries and control unnecessary processing costs.
Resource: https://cloud.google.com/bigquery/docs

SKILL 09: APACHE AIRFLOW
Mastery: Working Knowledge
Learning Period: Months 8–10
Topics
DAGs
Tasks
Operators
Dependencies
Scheduling
Logical Dates
DAG Runs
Retries
Timeouts
Backfills
Catchup
Connections
Variables
Logs
Failure Handling
Practical Project
Create a scheduled workflow that extracts Sales Data, validates it, loads it into BigQuery and executes dbt transformations.
Mastery Target
Build and troubleshoot a scheduled data workflow and demonstrate successful recovery after an intentional failure.
Resource: https://airflow.apache.org/docs/

SKILL 10: DOCKER
Mastery: Working Knowledge
Learning Period: Months 8–10
Topics
Containers
Images
Dockerfile
Docker Compose
Volumes
Bind Mounts
Container Networking
Environment Variables
Container Logs
Health Checks
Persistent Storage
Practical Project
Run PostgreSQL and your Python Data Integration Platform in a reproducible Docker environment.
Mastery Target
A new developer must be able to run your development environment using documented commands without manually installing every service.
Resource: https://docs.docker.com/

4. ADVANCED SKILLS — LEARN AFTER THE CORE FOUNDATION
These are not initial learning priorities. Learn them after completing the fundamental pipeline project.
Apache Spark / PySpark
Spark Architecture
DataFrames
Transformations
Actions
Spark SQL
Distributed Joins
Partitioning
Shuffle
Lazy Evaluation
Performance Tuning Fundamentals
Apache Kafka
Topics
Partitions
Brokers
Producers
Consumers
Consumer Groups
Offsets
Message Delivery Fundamentals
Infrastructure and Cloud
Cloud IAM
Cloud Storage
Infrastructure Fundamentals
Terraform
CI/CD
Monitoring
Kubernetes Fundamentals
Do not begin these subjects until you can build and operate a reliable batch data pipeline independently.

5. 12-MONTH LEARNING SEQUENCE
Period
Main Skills
Expected Outcome
Months 1–2
SQL, Python, PostgreSQL
Independent querying and basic data processing
Months 3–4
Data Modeling, Pandas, Power BI
Enterprise Sales and Inventory Intelligence
Months 5–6
Advanced SQL, dbt, BigQuery
Tested Analytical Data Warehouse
Months 7–8
ETL / ELT, API Ingestion, Airflow
Automated Data Integration Pipeline
Months 9–10
Docker, Cloud, PySpark Fundamentals
Reproducible Data Processing System
Months 11–12
Testing, Reliability, Performance, Documentation
Job-ready junior Data Engineering Portfolio

Start applying to relevant junior technical data and BI positions once your first project is complete. Do not wait until the twelfth month to start job searching.

6. DAILY LEARNING ROUTINE
Total: 4 Hours Per Day
Activity
Time
Theory and Documentation
45 Minutes
Coding Practice
75 Minutes
Project Development
90 Minutes
Debugging and Revision
30 Minutes

Learning Rules
Never consider watching a tutorial equivalent to learning a skill.
Write code independently before checking solutions.
Use small datasets to understand concepts before using large datasets.
Test edge cases such as NULL values, duplicate records and failed inputs.
Keep all meaningful projects version-controlled in GitHub.
Document your technical decisions.
Explain every important concept in simple language.
Do not move to the next technology simply because you have completed a course.

7. PORTFOLIO PROJECTS
Project 01: Enterprise Sales and Inventory Intelligence
Technologies: SQL, PostgreSQL, Python, Pandas, Power BI.
Features:
Customer Analysis
Sales Analysis
Inventory Analysis
Branch Performance
Revenue and Refund Analysis
Data Cleaning
Data Validation
Interactive Reporting
Project 02: Automated Data Integration Platform
Technologies: Python, PostgreSQL, dbt, BigQuery, Airflow, Docker.
Features:
API Data Ingestion
CSV / JSON Processing
Incremental Loading
Data Transformation
Automated Data Quality Tests
Scheduled Pipelines
Error Handling
Retry and Recovery
Warehouse Integration
Technical Documentation
Both projects must contain a README, architecture diagram, database schema, sample data, tests, setup instructions and demonstrated outputs.

8. FINAL SKILL PRIORITY CHECKLIST
Critical Core — Must Master
SQL
Python
Data Modeling
ETL / ELT
Database Engineering
Data Quality and Testing
Professional Working Knowledge
PostgreSQL
Pandas
Power BI
dbt
BigQuery
Airflow
Docker
Git and Linux Fundamentals
Advanced — Later Specialisation
PySpark
Apache Kafka
Advanced Cloud Architecture
Terraform
Kubernetes
Streaming Systems

FINAL OBJECTIVE
The ultimate goal is to become an engineer who can independently:
Understand a business data problem.
Design an appropriate database structure.
Extract data from different sources.
Process and transform that data.
Validate its correctness.
Load it into a reliable data warehouse.
Automate the complete pipeline.
Monitor failures and recover safely.
Explain the architecture and technical decisions.
The real measure of Data Engineering ability is not the number of technologies you know. It is your ability to build and maintain reliable data systems that solve actual business problems.

