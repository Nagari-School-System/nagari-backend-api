# Nagari API

FastAPI service for enquiries submitted through the [Nagari website](https://github.com/Nagari-School-System/nagari). It validates and stores requests, sends a notification through Resend, and exposes admin-key-protected review endpoints.

Production API: [nagari-api-prod.onrender.com](https://nagari-api-prod.onrender.com/health). Source: `backend/app/`.

## Local development

Requires Python 3.12 or newer. Run from `backend/`:

```sh
python -m venv .venv
# Activate the environment, then:
python -m pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --port 8000
```

The default `DATABASE_URL` uses local SQLite. Set `CORS_ORIGINS=http://localhost:3000` for the website. API documentation is at `http://localhost:8000/docs`.

## API

| Method | Path | Access | Purpose |
| --- | --- | --- | --- |
| GET | `/health` | Public | Service health |
| POST | `/api/demo-requests` | Public, rate limited | Submit an enquiry |
| GET | `/api/demo-requests` | `X-Admin-Key` | List and filter requests |
| PATCH | `/api/demo-requests/{id}/status` | `X-Admin-Key` | Set `New`, `Contacted`, or `Completed` |

Email delivery happens after the request is saved. If delivery fails, the record remains available and `email_sent` stays false.

## Checks

```sh
cd backend
pytest
```

## Production configuration

Render builds from the repository root with `cd backend && pip install -r requirements.txt` and starts `uvicorn app.main:app --host 0.0.0.0 --port $PORT --proxy-headers --forwarded-allow-ips="*"` from `backend/`. The health check is `/health`.

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | Nagari Neon Postgres connection |
| `RESEND_API_KEY` | Resend notification credential |
| `RESEND_FROM` | Verified sender address when available |
| `NOTIFY_EMAIL` | Inbox for enquiries |
| `CORS_ORIGINS` | Allowed website origin |
| `ADMIN_API_KEY` | Secret for review endpoints |
| `RATE_LIMIT_PER_HOUR` | Per-client submission limit |

Copy `backend/.env.example` for a local template. The Neon service definition is `backend/neon.ts`; deployment credentials belong in Render and Neon, not in the repository.
