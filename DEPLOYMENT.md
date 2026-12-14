# Deploy SmartEntry with Render and Supabase

The Render Blueprint creates a Django API (`smartentry-api`) and a Vite static
frontend (`smartentry-web`). Supabase provides PostgreSQL; authentication and all
application behavior remain in Django.

## Setup

1. In Supabase, open **Connect** and copy the **Session pooler** connection string
   (port `5432`). Replace its password placeholder with your database password.
2. Connect this repository to Render and create a Blueprint from `render.yaml`.
3. Enter the prompted environment values:
   - `DATABASE_URL`: the Supabase Session pooler connection string
   - `CORS_ALLOWED_ORIGINS`: the frontend URL, such as
     `https://smartentry-web.onrender.com`
   - `CSRF_TRUSTED_ORIGINS`: the same frontend URL
   - `VITE_API_BASE_URL`: the API URL ending in `/api`, such as
     `https://smartentry-api.onrender.com/api`

Use the exact URLs Render assigns and omit trailing slashes. Migrations run
automatically before each API deployment.

## Initialize the public demo

Use a dedicated demo database. In Render, set `SMARTENTRY_SEED_PUBLIC_DEMO`
to `true` on the API service for its first demo deploy. The build runs the
seed after migrations. Remove the variable after the deploy succeeds so
later builds preserve changes made by demo visitors.

To seed manually, run `python manage.py seed_demo_data --public-demo` from
`backend/config` with the demo database and Django settings configured.
Use a trusted local terminal for a free API instance, since Render Shell
requires a paid instance. If you need a private platform admin, create it
separately with `python manage.py createsuperuser`.

The public seed loads Acme Holdings and Northstar Logistics with sample
visitors and incidents. For a visitor walkthrough, share a reception login
such as `reception@acme-holdings.example.com` and the sample password
`SmartEntry123!` (or the value supplied with `--password`). Keep the
platform administrator's credentials private and use a different password.

Redeploy the frontend if `VITE_API_BASE_URL` changes because Vite embeds it during
the build.
