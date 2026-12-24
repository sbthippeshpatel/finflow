# FinFlow — Personal Finance Dashboard

FinFlow is a full-stack personal finance tracker built with React, Spring Boot, and PostgreSQL.

## Features

- Financial dashboard with monthly income, expenses, balance, and transaction count
- Create, search, filter, and delete income/expense transactions
- Seven-day cash-flow chart
- FinFlow Assistant with rule-based spending and saving responses
- REST API, request validation, PostgreSQL persistence, and an Actuator health endpoint
- Docker Compose setup for local development

## Technology stack

- **Frontend:** React 18, Vite, Recharts, Lucide React
- **Backend:** Java 21, Spring Boot 3.5.5, Spring Web, Spring Data JPA, Bean Validation
- **Database:** PostgreSQL
- **Deployment:** Render (Docker Web Service + Static Site + managed PostgreSQL)

## Run locally with Docker Compose

Requirements: Docker Desktop with Docker Compose.

From the repository root:

```bash
docker compose up --build
```

Open:

- Frontend: http://localhost:3000
- Backend health: http://localhost:8081/actuator/health

The Compose setup starts PostgreSQL, the Spring Boot API, and the Nginx-served React build. PostgreSQL data is stored in the named `finflow_data` volume.

To stop the services:

```bash
docker compose down
```

To stop the services and delete the local database volume as well:

```bash
docker compose down -v
```

The second command permanently removes the local Compose database data.

## Run locally without Docker

### 1. Start PostgreSQL

Create a PostgreSQL database named `finflow`. The default local configuration expects:

- Host: `localhost`
- Port: `5432`
- Database: `finflow`
- Username: `postgres`
- Password: `root`

These defaults can be overridden using `SPRING_DATASOURCE_URL`, `DB_USERNAME`, and `DB_PASSWORD`.

### 2. Start the backend

From the repository root:

```bash
cd backend
mvn spring-boot:run
```

The backend uses port `8081` by default when no `PORT` environment variable is set.

### 3. Start the frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the Vite URL printed in the terminal (normally http://localhost:5173).

The frontend defaults to `http://localhost:8081` for the API. To use another backend URL, create `frontend/.env` from `frontend/.env.example` and set `VITE_API_URL`. Vite reads this variable when the frontend starts or builds.

## API endpoints

- `GET /api/transactions` — list transactions; supports optional `search` and `type` query parameters
- `POST /api/transactions` — create a transaction
- `DELETE /api/transactions/{id}` — delete a transaction
- `GET /api/dashboard/summary` — monthly totals and recent transactions
- `POST /api/assistant/chat` — rule-based budgeting assistant
- `GET /actuator/health` — application health

Example transaction payload:

```json
{
  "title": "Monthly salary",
  "category": "Salary",
  "amount": 45000,
  "type": "INCOME",
  "transactionDate": "2026-10-14",
  "notes": "October salary"
}
```

## Render deployment

The current deployment uses two separate Render services:

- **Backend Web Service:** `finflow-api-fresh`
- **Frontend Static Site:** `finflow-frontend-fresh`

The backend connects to a Render-managed PostgreSQL database using environment variables. The frontend is built as a static Vite site and uses `VITE_API_URL` to call the backend.

Current service URLs:

- Frontend: https://finflow-frontend-fresh.onrender.com
- Backend: https://finflow-api-fresh.onrender.com
- Backend health: https://finflow-api-fresh.onrender.com/actuator/health

See [DEPLOYMENT.md](DEPLOYMENT.md) for the Render configuration and deployment checklist.

## Security and project limitations

This is a portfolio MVP, not a production-ready personal banking system. It currently has no user authentication or per-user data isolation. Do not store real or sensitive financial information in a publicly accessible deployment.

- Never commit production database credentials or API secrets.
- Keep production credentials in Render environment settings.
- Before handling real financial data, implement authentication, authorization, per-user data isolation, stronger operational security, and appropriate backups.
- The FinFlow Assistant is rule-based; it is not connected to a hosted LLM.
