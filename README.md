# Medical Device Manufacturing Analytics

## Overview
An end-to-end data analytics solution for medical device manufacturing operations.
This project focuses on data specification design, source-to-target mapping, data quality
validation, and BI dashboard development across product hierarchy, seller, order, and
invoice systems. Ensures accurate data flow and reporting readiness for operations leadership.

## Tech Stack
- **Language:** Python, SQL
- **Documentation:** XML, Visio, Excel
- **BI & Visualization:** Tableau, Power BI
- **Database:** PostgreSQL, Snowflake
- **Cloud:** AWS (S3, Lambda, CloudWatch)

## Project Structure
medical-device-analytics/
├── README.md
├── etl/
│   ├── extract.py
│   ├── transform.py
│   └── load.py
├── validation/
│   ├── data_quality_checks.py
│   └── schema_validator.py
├── sql/
│   ├── profiling_queries.sql
│   └── validation_queries.sql
├── xml/
│   ├── data_specification.xml
│   └── product_hierarchy_schema.xsd
├── docs/
│   ├── data_dictionary.xlsx
│   ├── source_to_target_mapping.xlsx
│   ├── er_diagram.vsdx
│   └── data_flow_diagram.vsdx
└── tests/
    └── test_pipeline.py

## Key Features
- XML-based data specifications for medical device manufacturing workflows
- Source-to-target mapping across product hierarchy, seller, order, and invoice systems
- Automated data quality validation and schema consistency checks
- SQL-based data profiling to identify upstream schema changes and anomalies
- Tableau and Power BI dashboards for production output, inventory, and quality control
- Pipeline monitoring and alerting via AWS CloudWatch

## Data Domains Covered
| Domain | Description |
|---|---|
| Product Hierarchy | Product categories, sub-categories, SKUs, and device classifications |
| Seller Records | Seller IDs, hierarchy levels, region mappings, and contract data |
| Order Data | Order IDs, quantities, fulfillment status, and delivery timelines |
| Invoice Records | Invoice amounts, billing status, payment terms, and reconciliation |

## Setup & Installation
git clone https://github.com/your-username/medical-device-analytics.git
cd medical-device-analytics
pip install -r requirements.txt

## Usage
# Run ETL pipeline
python etl/extract.py
python etl/transform.py
python etl/load.py

# Run data quality checks
python validation/data_quality_checks.py

# Validate XML schema
python validation/schema_validator.py

# Run tests
pytest tests/

## Data Flow
1. Extract data from upstream manufacturing, inventory, and order source systems
2. Parse and validate XML-based data specifications and schemas
3. Apply source-to-target field mappings and transformations
4. Validate data quality, schema consistency, and referential integrity
5. Load clean, validated data into Snowflake reporting layer
6. Refresh Tableau and Power BI dashboards for operations leadership
7. Monitor pipeline health and alert on anomalies via AWS CloudWatch

## Dashboards
| Dashboard | Tool | Audience |
|---|---|---|
| Production Output Tracker | Tableau | Operations Leadership |
| Inventory Levels Monitor | Power BI | Supply Chain Team |
| Quality Control Metrics | Tableau | QA & Compliance Team |
| Data Quality KPIs | Power BI | IT & Data Teams |

## Documentation
- Data Dictionary: Field-level definitions, data types, and business rules for all entities
- Source-to-Target Mapping: Field-level mapping from source systems to target reporting layer
- ER Diagram: Entity relationships across product, seller, order, and invoice domains
- Data Flow Diagram: End-to-end data movement from source systems to BI dashboards

## Compliance & Governance
- Data governance practices enforced at ingestion and transformation layers
- Audit logging for all pipeline runs and schema changes
- Access controls and role-based permissions on sensitive manufacturing data
