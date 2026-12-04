# spring-boot-catalog-api

A Spring Boot REST API for a product catalog: items belong to a category and can be available
in several countries. Layered design (controller, service, repository) with DTOs mapped by
MapStruct, a PostgreSQL schema with SQL migrations, and unit tests for the services and mappers.

## Run

```bash
export DB_PASSWORD=<choose a password>
docker compose up -d          # PostgreSQL 16 on localhost:5432, database "midterm"
./mvnw spring-boot:run        # http://localhost:8009
```

The database password is read from the `DB_PASSWORD` environment variable by both
`docker-compose.yml` and `application.properties`.

## Endpoints

Each resource has the same CRUD set:

| Method | Path | Description |
| --- | --- | --- |
| GET | `/item`, `/category`, `/country` | List all |
| GET | `/{resource}/{id}` | Get one |
| POST | `/{resource}` | Create |
| PUT | `/{resource}/{id}` | Update |
| DELETE | `/{resource}/{id}` | Delete |

## Data model

| Table | Columns |
| --- | --- |
| `t_category` | `category_id`, `category` |
| `t_country` | `id`, `code`, `country` |
| `t_item` | `id`, `name`, `description`, `price`, `category_id` |
| `t_item_countries` | `item_id`, `country_id` (many-to-many) |

## Tests

```bash
./mvnw test       # runs against an in-memory H2 database in PostgreSQL mode
```

## Stack

Java 17, Spring Boot 3.5 (Web, Data JPA), MapStruct, Lombok, Flyway, PostgreSQL 16, H2, JUnit,
Docker Compose.
