# Workout API

FastAPI service for managing atletas (athletes), categorias (categories), and centros de treinamento (training centers). Async SQLAlchemy with PostgreSQL, pagination via `fastapi-pagination`, and Alembic migrations.

## Stack
- FastAPI + Uvicorn
- SQLAlchemy (async) + PostgreSQL
- Pydantic v2 + pydantic-settings
- Alembic migrations
- Docker (optional) for local DB

## Getting started (local)
1) Python 3.12+ and PostgreSQL 11+ available.
2) Create a virtual env and install deps:
   ```bash
   python -m venv .venv
   .venv/Scripts/activate          # Windows PowerShell
   pip install -r requirements.txt
   ```
3) Configure the database URL (defaults to `postgresql+asyncpg://workout_user:workout_password@localhost/workout_db`). You can override via env var:
   ```bash
   setx DB_URL "postgresql+asyncpg://user:pass@localhost/dbname"
   ```
4) Apply migrations:
   ```bash
   alembic upgrade head
   ```
5) Run the API:
   ```bash
   uvicorn workout_api.main:app --reload
   ```
6) Open docs at http://localhost:8000/docs (Swagger) or http://localhost:8000/redoc.

## Using Docker for the database
Spin up PostgreSQL with the included compose file:
```bash
docker-compose up -d db
```
This exposes Postgres on `localhost:5432` with database `workout_db`, user `workout_user`, password `workout_password`.

## Configuration
- `DB_URL`: async SQLAlchemy URL. Defined in [workout_api/configs/settings.py](workout_api/configs/settings.py#L1-L9) and read from environment.
- Database session helper in [workout_api/configs/database.py](workout_api/configs/database.py#L1-L16).

## Data model overview
- `Categoria`: unique `nome` (e.g., Rx, Scale).
- `CentroTreinamento`: `nome`, `endereco`, `proprietario`.
- `Atleta`: personal data (`nome`, `cpf` unique, `idade`, `peso`, `altura`, `sexo`) linked to a `Categoria` and a `CentroTreinamento`.

## API surface (main routes)
- `/categorias`
  - `POST /`: create category.
  - `GET /`: list categories (filter `nome`).
  - `GET /{id}`: get category by UUID.
- `/centros-treinamento`
  - `POST /`: create training center.
  - `GET /`: list all centers.
  - `GET /{id}`: get center by UUID.
- `/atletas`
  - `POST /`: create athlete (requires existing `categoria.nome` and `centro_treinamento.nome`).
  - `GET /`: list athletes with optional filters `nome` and `cpf` (paginated).
  - `GET /{id}`: get athlete by UUID.
  - `PATCH /{id}`: partial update (e.g., `nome`, `idade`).
  - `DELETE /{id}`: remove athlete.

### Request examples
- Create categoria
  ```http
  POST /categorias
  Content-Type: application/json
  {
    "nome": "Scale"
  }
  ```
- Create centro de treinamento
  ```http
  POST /centros-treinamento
  Content-Type: application/json
  {
    "nome": "CT King",
    "endereco": "Rua das Flores, 123",
    "proprietario": "João Silva"
  }
  ```
- Create atleta (requires existing categoria and centro)
  ```http
  POST /atletas
  Content-Type: application/json
  {
    "nome": "Maria Souza",
    "cpf": "1235678900",
    "idade": 25,
    "peso": 70.5,
    "altura": 1.75,
    "sexo": "F",
    "categoria": { "nome": "Scale" },
    "centro_treinamento": { "nome": "CT King" }
  }
  ```

## Pagination
`GET /atletas` supports pagination parameters from `fastapi-pagination` (e.g., `page`, `size`). The pagination is wired via `add_pagination` in [workout_api/main.py](workout_api/main.py#L1-L7) and [workout_api/atleta/controller.py](workout_api/atleta/controller.py#L1-L123).

## Migrations
- Alembic is configured; base migration lives in `alembic/versions`. Typical commands:
  ```bash
  alembic revision -m "add something"
  alembic upgrade head
  alembic downgrade -1
  ```

## Project layout
- `workout_api/main.py`: FastAPI app factory, router registration, pagination hook.
- `workout_api/routers.py`: aggregates feature routers.
- `workout_api/configs/*`: settings (`DB_URL`) and async DB session factory.
- `workout_api/categorias`, `workout_api/centro_treinamento`, `workout_api/atleta`: models, schemas, and controllers for each domain.
- `alembic/`: migration environment and versioned scripts.

## Development tips
- Run tests or linting as needed (not included by default).
- Use Swagger UI for quick checks and try-it-out requests.
- For troubleshooting DB connections, confirm `DB_URL` matches your running Postgres instance.
