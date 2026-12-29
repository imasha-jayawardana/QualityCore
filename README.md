# QualityCore

QualityCore is a Quality Engineering Management Platform portfolio project. Its goal is to bring test case management, test execution, defect tracking, requirements, and reporting into one application for QA and software teams.

Development is incremental: features will be implemented and verified one module at a time. The current repository is the Spring Boot foundation; the feature modules and frontend are planned work, not yet implemented.

## Current foundation

- Java 21 and Spring Boot 4.2.1
- Maven
- Spring MVC REST support, Spring Data JPA, and Bean Validation
- PostgreSQL
- A starter Spring application-context test

## Prerequisites

- JDK 21
- Git
- PostgreSQL running locally, with a database named `qualitycore_db`
- A PostgreSQL user with access to that database

## Configuration

The application connects to `jdbc:postgresql://localhost:5432/qualitycore_db` as `postgres`. The password is read from the `DB_PASSWORD` environment variable and is not stored in the repository.

Set the variable in PowerShell for the current terminal session:

```powershell
$env:DB_PASSWORD = "your-local-database-password"
```

`.env.example` documents the required variable with a placeholder. Spring Boot does not automatically load `.env` files; set `DB_PASSWORD` in your shell or IDE run configuration. Do not commit real credentials or local secret files.

Hibernate currently uses `ddl-auto=update` for local development. It can adjust the schema as entities are added, so preserve database backups and review schema changes. Before the schema becomes important, migrate to Flyway by introducing ordered migration scripts, reconciling the existing database schema with a baseline, and verifying the migration against a copy of the database. After the existing schema is represented in migrations, set Hibernate schema management to `validate` (or `none`) and let Flyway own schema changes. Do not enable migrations against existing data until the baseline and scripts have been checked to avoid destructive changes.

## Run locally

From the project root, with `DB_PASSWORD` set and PostgreSQL available:

```powershell
./mvnw.cmd spring-boot:run
```

The backend listens on `http://localhost:8080`. The REST API and frontend modules will be documented here as they are implemented.

## Test

```powershell
./mvnw.cmd test
```

The current context-load test starts the Spring application and therefore requires a reachable PostgreSQL database and `DB_PASSWORD`.

## Architecture direction

The application will use a layered Spring architecture: REST controllers, services, repositories, entities, request/response DTOs, and centralized error handling. The frontend is planned as HTML, CSS, and modular JavaScript served by Spring Boot. Development will proceed by vertical feature modules so each module can be reviewed and tested before moving on.

## Screenshots

Screenshots will be added after the application has user-facing features.

## Planned improvements

- Test case and suite management
- Requirements and coverage tracking
- Manual test execution history
- Defect tracking
- Data-backed dashboard and CSV reports
- Authentication and role-based access
- Automation execution integration
- Flyway-managed database migrations
