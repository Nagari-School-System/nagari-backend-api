# Nagari API

FastAPI service for school enquiries from the [Nagari public website](https://github.com/Nagari-School-System/nagari). It validates submissions, stores them in Postgres, and sends a notification through Resend when configured. This service is separate from the [school portal Django API](https://github.com/Nagari-School-System/school_management_system).

**Production:** [nagari-api-prod.onrender.com](https://nagari-api-prod.onrender.com/health) · **Source:** `backend/app/` · **Database:** Nagari Neon project `sparkling-wave-77361681`.

## Request flow and API

The contact form sends a school enquiry to `POST /api/demo-requests`. The legacy “demo request” name appears in the route, model and table; it describes a real enquiry, not sample data. The API validates the fields, checks a honeypot and a per-client rate limit, stores the request, and queues email delivery after the response. A failed email does not delete the saved request; `email_sent` remains false.

| Method | Path | Access | Result |
| --- | --- | --- | --- |
| GET | `/health` | Public | Process health |
| POST | `/api/demo-requests` | Public, rate limited | Create an enquiry; returns HTTP 201 |
| GET | `/api/demo-requests` | `X-Admin-Key` | List requests, optionally filter by `status` and paginate with `limit`/`offset` |
| PATCH | `/api/demo-requests/{id}/status` | `X-Admin-Key` | Set `New`, `Contacted` or `Completed` |
| GET | `/docs` | Public | FastAPI OpenAPI UI |

The admin review endpoints are API endpoints, not a browser admin console. Do not put `ADMIN_API_KEY` in the public website.

## Run locally

Use Python 3.12 or newer. From `backend/`:

```sh
python -m venv .venv
# Activate .venv for your shell.
python -m pip install -r requirements.txt
cp .env.example .env
python -m uvicorn app.main:app --reload --port 8000
```

PowerShell: activate with `.venv\Scripts\Activate.ps1` and copy the template with `Copy-Item .env.example .env`. The template defaults to local SQLite and allows `http://localhost:3000`. Set `RESEND_API_KEY` and a verified `RESEND_FROM` only when testing email delivery; otherwise submissions are still stored. Visit `http://localhost:8000/docs`.

## Validate and deploy

```sh
cd backend
python -m pytest
```

Render service `nagari-api-prod` builds `main` from [Nagari-School-System/nagari-backend-api](https://github.com/Nagari-School-System/nagari-backend-api). Its build command is `cd backend && pip install -r requirements.txt`; its start command runs Uvicorn against `app.main:app` on Render's `PORT`. The app creates its SQLAlchemy tables at startup. Render's production `DATABASE_URL` points to the Nagari Neon Postgres database; the local SQLite default is only for development.

| Environment variable | Purpose |
| --- | --- |
| `DATABASE_URL` | Production Postgres URL; local default is SQLite |
| `CORS_ORIGINS` | Comma-separated allowed browser origins, including the public website |
| `RESEND_API_KEY` | Preferred HTTPS email provider credential |
| `RESEND_FROM` | Sender address; verify it in Resend before production use |
| `NOTIFY_EMAIL` | Inbox receiving enquiry notifications |
| `ADMIN_API_KEY` | Server-side key for review endpoints |
| `RATE_LIMIT_PER_HOUR` | Submission limit per client |
| `SMTP_*` | Optional fallback when Resend is not configured |

Keep values in Render and ignored `backend/.env`, not in the repository. `backend/neon.ts` records Neon development configuration; it does not replace the Render database environment variable.

For the complete architecture, ownership map, release process and troubleshooting, see the [Nagari project guide](https://github.com/Nagari-School-System/school_management_system/blob/main/docs/PROJECT_GUIDE.md).
