# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

### Build & Run
```bash
# Run the application (default H2 in-memory DB)
./mvnw spring-boot:run

# Run with MySQL profile
./mvnw spring-boot:run -Dspring-boot.run.profiles=mysql

# Run with PostgreSQL profile
./mvnw spring-boot:run -Dspring-boot.run.profiles=postgres

# Build container image
./mvnw spring-boot:build-image

# Recompile CSS from SCSS sources
./mvnw package -P css
```

### Testing
```bash
# Run all tests
./mvnw test

# Run a single test class
./mvnw test -Dtest=OwnerControllerTests

# Run a single test method
./mvnw test -Dtest=OwnerControllerTests#testInitCreationForm
```

### Code Quality
```bash
# Validate formatting and checkstyle (runs automatically during build)
./mvnw validate

# Apply Spring Java Format
./mvnw spring-javaformat:apply
```

### Gradle (alternative build tool)
```bash
./gradlew bootRun
./gradlew test
```

## Architecture

Spring Boot 4.x MVC application using Thymeleaf for server-side rendering. The codebase is organized into three domain packages plus shared model and system packages:

- **`owner`** — Core domain: `Owner`, `Pet`, `Visit`, `PetType` entities with their controllers, repositories, validators, and formatters. All pet and visit management flows through `OwnerController`, `PetController`, and `VisitController`.
- **`vet`** — Veterinarian domain: `Vet` and `Specialty` entities. `VetController` serves both an HTML view (`/vets.html`) and a JSON REST endpoint (`/vets`).
- **`model`** — Shared base classes: `BaseEntity` (JPA mapped superclass with auto-generated `id`), `NamedEntity` (adds `name`), `Person` (adds `firstName`/`lastName`).
- **`system`** — Infrastructure: `CacheConfiguration` (Caffeine cache), `WebConfiguration` (resource handling), `WelcomeController`, `CrashController` (for testing error handling).

### Data Layer
- Spring Data JPA repositories; no service layer — controllers inject repositories directly.
- Default database is H2 (in-memory). Profiles `mysql` and `postgres` switch to persistent databases via `application-mysql.properties` / `application-postgres.properties`.
- SQL schema and seed data are in `src/main/resources/db/{h2,mysql,postgres}/`.
- Caching is applied to vet data via `CacheConfiguration`.

### Frontend
- Thymeleaf templates in `src/main/resources/templates/`.
- CSS in `src/main/resources/static/resources/css/petclinic.css` — generated from `src/main/scss/petclinic.scss` using the `css` Maven profile.
- Bootstrap 5 and Font Awesome served as WebJars.
- i18n message bundles in `src/main/resources/messages/`.

### Testing Strategy
- `@WebMvcTest` slice tests for each controller (e.g., `OwnerControllerTests`).
- `PetClinicIntegrationTests` — full Spring context with H2; also doubles as a runnable `main()` for IDE-based development with Spring Boot DevTools.
- `MySqlIntegrationTests` — uses Testcontainers to spin up MySQL in Docker.
- `PostgresIntegrationTests` — uses Docker Compose for PostgreSQL.

### Code Style
- Spring Java Format is enforced via `spring-javaformat-maven-plugin` during `validate` phase.
- nohttp Checkstyle enforces HTTPS URLs throughout the codebase.
- All commits require a `Signed-off-by` trailer (DCO).

## Data Model

### Inheritance Hierarchy
- `BaseEntity` (id) → `NamedEntity` (+ name) → `PetType`, `Specialty`, `Pet`
- `BaseEntity` → `Person` (firstName, lastName) → `Owner`, `Vet`
- `Visit` extends `BaseEntity` directly

### Key Relationships
- `Owner` @OneToMany → `Pet` (cascade all, eager, ordered by name)
- `Pet` @ManyToOne → `PetType`; @OneToMany → `Visit` (cascade all, eager, ordered by date ASC)
- `Vet` @ManyToMany → `Specialty` via `vet_specialties` join table
- `Owner.telephone` must be exactly 10 digits

### Architecture Rules
- No service layer — controllers talk directly to repositories
- `Owner` is the aggregate root: saving an Owner persists its full Pet + Visit graph
- `Vets` are fully independent from the Owner/Pet graph
- Use `isNew()` (id == null) to distinguish transient vs. persisted objects — do not check id directly
