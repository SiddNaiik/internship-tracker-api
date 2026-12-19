# Internship Tracker API

[![CI](https://github.com/SiddNaiik/internship-tracker-api/actions/workflows/tests.yml/badge.svg)](https://github.com/SiddNaiik/internship-tracker-api/actions/workflows/tests.yml)

A FastAPI backend for tracking internship applications. Each user can manage their own companies and applications, search companies by name, and filter applications by company or status. The API uses JWT bearer tokens for authentication and SQLAlchemy to store records in PostgreSQL.

## Quick start with Docker Compose

Start Docker Desktop or Docker Engine with the Compose plugin. The local setup uses host ports `8000` and `5432`. From the root of your cloned repository, run:

```sh
docker compose up --build
```

Compose builds the Python 3.11 API image and starts PostgreSQL 16. Once the database passes its health check, the API runs Alembic migrations and starts Uvicorn. All dependencies and local settings come from the image and Compose configuration.

When the log shows `Application startup complete`, open [Swagger UI](http://localhost:8000/docs) to try the API. The [health endpoint](http://localhost:8000/health) returns `{"status":"ok"}`, and the [OpenAPI schema](http://localhost:8000/openapi.json) lists the request and response formats.

To stop the stack, press Ctrl+C, then run `docker compose down` to remove the containers. PostgreSQL keeps your records in the `postgres_data` volume for the next run.

## Try an application in Swagger UI

For each request below, expand the endpoint, select **Try it out**, enter the request body or query parameters, and select **Execute**.

1. **Register** with `POST /auth/register` using the example below. Copy the `access_token` from the response. On later visits, use `POST /auth/login` with the same credentials to get a fresh token.

   ```json
   {"email": "reviewer@example.com", "password": "local-demo-123"}
   ```

2. **Authorize** at the top of Swagger UI. Paste just the token value into the bearer field and select **Authorize**.
3. **Create a company** with `POST /companies`. Use `{"name": "Example Labs"}` as the request body and copy the company's `id` from the response.
4. **Track a role** with `POST /applications`. Replace `1` below with the company ID you received.

   ```json
   {"company_id": 1, "role_title": "Software Engineering Intern", "status": "applied"}
   ```

5. **Find the application** with `GET /applications`. Set the `status` filter to `applied` and check that the response includes the role you just created.

## Data model

Each company belongs to a user. Each application belongs to the same user as its company and records a role title, status, optional location, and optional job URL. Company and application routes support creating, listing, retrieving, updating, and deleting the signed-in user's records.

Applications default to `applied`. The accepted status values are `applied`, `online_assessment`, `interview`, `offer`, `rejected`, and `withdrawn`.

## Tests

With the stack running, execute the tests from a second terminal in the repository root:

```sh
docker compose exec api python -m pytest -q
```

The tests cover registration and login, creating and listing companies, and application status validation. Each test uses its own in-memory SQLite database, so running the suite preserves your demo data. GitHub Actions runs pytest on every push and pull request. [CI workflow](.github/workflows/tests.yml)

## Project structure

| Path | Purpose |
| --- | --- |
| `app/api/` | Authentication, company, and application routes |
| `app/models/` and `app/schemas.py` | SQLAlchemy models and Pydantic request and response schemas |
| `app/start.py` | Runs migrations and starts the API |
| `alembic/versions/` | Database schema migrations |
| `tests/` | API tests and SQLite fixtures |
| `Dockerfile` and `docker-compose.yml` | API image, PostgreSQL service, and persistent storage |

## Deployment

The Compose configuration uses development credentials for local review. The Render blueprint configures a managed PostgreSQL database, supplies its connection string as `DATABASE_URL`, generates a `JWT_SECRET_KEY`, and runs the same `python -m app.start` entry point. [Render blueprint](render.yaml)

## License

MIT