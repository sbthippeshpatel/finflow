# FinFlow — Deployment Guide

This guide documents the current Render deployment and the local Docker Compose setup.

## Current Render services

| Component | Render service | URL |
|---|---|---|
| Frontend | `finflow-frontend-fresh` (Static Site) | https://finflow-frontend-fresh.onrender.com |
| Backend | `finflow-api-fresh` (Docker Web Service) | https://finflow-api-fresh.onrender.com |
| Backend health | Spring Boot Actuator | https://finflow-api-fresh.onrender.com/actuator/health |

The backend and frontend are separate services. The frontend must be configured with the public backend URL at build time.

## 1. PostgreSQL database

Create or select the PostgreSQL database intended for this deployment in Render.

In the backend service's environment settings, configure the database values from the Render database dashboard:

- `SPRING_DATASOURCE_URL` — JDBC-formatted internal connection URL, for example `jdbc:postgresql://HOST:PORT/DATABASE`
- `DB_USERNAME` — database username
- `DB_PASSWORD` — database password

Use the database's **internal** connection details when the database and backend are in the same Render region. Do not commit these values to GitHub or put them in documentation.

## 2. Backend — Render Web Service

Create a Web Service connected to the `main` branch of `sbthippeshpatel/finflow`.

Recommended configuration for the repository layout:

| Setting | Value |
|---|---|
| Name | `finflow-api-fresh` |
| Branch | `main` |
| Language | Docker |
| Root Directory | Leave blank (repository root) |
| Docker Build Context Directory | `backend` |
| Dockerfile Path | `backend/Dockerfile` |
| Health Check Path | `/actuator/health` |

The build context and Dockerfile path are relative to the repository root when Root Directory is blank. Do not set the Root Directory to `backend` at the same time as using the paths above.

### Backend environment variables

Set these in the Render service's Environment page:

| Key | Value |
|---|---|
| `SPRING_DATASOURCE_URL` | JDBC URL for the Render PostgreSQL database |
| `DB_USERNAME` | Render database username |
| `DB_PASSWORD` | Render database password |

Render supplies the service port through `PORT`. Leave it to Render; the Spring Boot configuration reads `${PORT:8081}`. The fallback `8081` is for local development.

After deployment, open:

`https://finflow-api-fresh.onrender.com/actuator/health`

A healthy service returns a JSON response with `"status":"UP"`.

The root URL (`/`) is not a frontend page and may show Spring Boot's Whitelabel 404 page. This is expected; use the health endpoint to check the backend.

## 3. Frontend — Render Static Site

Create a Static Site connected to the same repository and `main` branch.

| Setting | Value |
|---|---|
| Name | `finflow-frontend-fresh` |
| Branch | `main` |
| Root Directory | `frontend` |
| Build Command | `npm install && npm run build` |
| Publish Directory | `dist` |

Because the Root Directory is `frontend`, the build command runs inside that folder and the publish directory is `dist` (not `frontend/dist`).

### Frontend environment variable

Add this variable to the Static Site's build environment:

| Key | Value |
|---|---|
| `VITE_API_URL` | `https://finflow-api-fresh.onrender.com` |

`VITE_API_URL` is embedded into the frontend during the Vite build. If the backend URL changes, update this variable and trigger a new frontend deploy.

## 4. Deployment verification

1. Confirm the backend deploy status is **Live**.
2. Open the backend health URL and confirm it reports `"status":"UP"`.
3. Open the frontend URL.
4. Add an income transaction and confirm the dashboard totals update.
5. Add an expense transaction and confirm the totals and cash-flow chart update.
6. Open the Transactions page and confirm both records appear with the correct dates and amounts.
7. Refresh the browser and confirm the records remain available from PostgreSQL.
8. Test the FinFlow Assistant.

If the frontend loads but data does not, check that `VITE_API_URL` is set to the backend's public URL and redeploy the frontend. Also check the backend logs and database environment variables.

## 5. Local Docker Compose deployment

From the repository root, run:

```bash
docker compose up --build
```

Local addresses:

- Frontend: http://localhost:3000
- Backend health: http://localhost:8081/actuator/health

The Compose file builds the backend from `./backend` and the frontend from `./frontend`. It starts PostgreSQL first and waits for its health check before starting the backend.

Stop the stack:

```bash
docker compose down
```

Remove the local database volume too (destructive):

```bash
docker compose down -v
```

## 6. GitHub update workflow

After changing documentation, review and commit only the documentation files:

```bash
git status
git diff -- README.md DEPLOYMENT.md
git add README.md DEPLOYMENT.md
git commit -m "Update FinFlow deployment documentation"
git push origin main
```

## Important limitations and security

- The application currently has no authentication or multi-user isolation. Anyone who can access the public app may be able to view or modify its shared data. Do not enter real personal financial information.
- The FinFlow Assistant is rule-based and does not call a hosted AI model.
- Keep database passwords and other secrets in Render environment settings. Never commit them to GitHub.
- Render free web services may spin down after inactivity, so the first request after an idle period can take noticeably longer.
- Keep existing production resources until a replacement deployment has been fully tested.
