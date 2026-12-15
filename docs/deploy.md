# Deploying the web app and the API

The online demo runs two parts:

| Part | Host | Config |
|---|---|---|
| FastAPI backend + PostgreSQL | Render (free plan) | `render.yaml` |
| Next.js frontend (`web/`) | Vercel (free plan) | Vercel project settings |

The data platform (Kafka, Spark, Airflow, MinIO, Grafana) is not part of the online demo;
run it locally with `make up` or `scripts/up.ps1`.

## 1. Backend on Render

1. Render -> **New** -> **Blueprint**, connect GitHub and pick this repository.
2. Render reads `render.yaml` and asks for three values:
   - `GROQ_API_KEY`: a key from console.groq.com
   - `ADMIN_PASSWORD` and `DEMO_PASSWORD`: passwords for the two accounts the seed creates
3. **Apply**. The first build takes a few minutes. When it is live, open
   `https://<service>.onrender.com/health`; it should show `"llm_enabled": true`.

The free plan sleeps after 15 minutes without traffic; the first request after that
takes about 30 seconds.

## 2. Frontend on Vercel

1. Vercel -> **Add New** -> **Project**, import this repository.
2. **Root Directory**: `web`.
3. **Environment Variables**: `API_PROXY_TARGET` = the Render URL, for example
   `https://sql-agent-api.onrender.com` (no trailing slash).
4. **Deploy**.

The browser calls `/api/...` on the Vercel domain, and Vercel forwards it to Render, so the
frontend and API share one origin and no CORS setup is needed. `API_PROXY_TARGET` is read
at build time: redeploy on Vercel after changing it.
