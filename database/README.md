# QueryMind – Database

## Overview

The database module manages the relational database structure and sample data required by QueryMind.

PostgreSQL will be used as the primary database.

## Database Responsibilities

- Store employee information for initial development.
- Define database tables and relationships.
- Maintain primary and foreign key constraints.
- Provide schema information for AI-based SQL generation.
- Support query testing and validation.

## Planned Database Components

- Database schema scripts.
- Table creation scripts.
- Sample data insertion scripts.
- Constraints and relationships.
- Query testing scripts.

## Initial Database

Database Name: `querymind_db`

Initial Table: `employees`

Planned Columns:

| Column | Data Type | Description |
|---|---|---|
| employee_id | INTEGER | Employee identifier |
| name | VARCHAR | Employee name |
| department | VARCHAR | Employee department |
| salary | DECIMAL | Employee salary |
| email | VARCHAR | Employee email |

## Development Status

Database implementation is planned as the first technical development milestone.