# QueryMind – Backend

## Overview

The backend is responsible for processing user requests, communicating with the AI model, generating SQL queries, validating queries, and interacting with the PostgreSQL database.

## Technology Stack

- Java
- Spring Boot
- Spring Web
- JDBC
- PostgreSQL
- Maven
- LLM API integration

## Responsibilities

1. Receive natural-language questions through REST APIs.
2. Retrieve database schema information.
3. Communicate with the AI model.
4. Generate SQL queries.
5. Validate generated SQL statements.
6. Execute permitted read-only queries.
7. Return structured results to the frontend.
8. Handle application and database errors.

## Planned Package Structure

```text
backend/
└── src/
    └── main/
        └── java/
            └── com/querymind/
                ├── controller/
                ├── service/
                ├── repository/
                ├── entity/
                ├── dto/
                ├── ai/
                ├── sql/
                └── config/
```

## Development Status

Backend implementation has not started yet.

## Future Improvements

- Authentication and authorization.
- SQL query validation.
- Exception handling.
- Unit and integration testing.
- Logging and monitoring.