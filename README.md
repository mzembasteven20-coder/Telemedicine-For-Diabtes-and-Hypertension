Telemedicine App — Local Hosting & Supabase Deployment

Quick local hosting and Supabase deployment steps

Prerequisite
- Replace placeholders in `supabase/config.js` with your Supabase project values, or add meta tags to `index.html` (see below).

Provide Supabase credentials
- Option A: Edit `supabase/config.js` and set `SUPABASE_URL` and `SUPABASE_ANON_KEY`.
- Option B: Add these meta tags into `index.html` head:

  <meta name="supabase-url" content="https://your-project.supabase.co">
  <meta name="supabase-anon-key" content="YOUR_ANON_KEY">

Local quick serve (choose one)
- Python 3 (recommended, zero deps):

```bash
# from project root (where index.html lives)
python -m http.server 8000
# then open http://localhost:8000
```

Telemedicine App — Local Hosting & Supabase Deployment

This README explains how to configure the app to communicate reliably with Supabase and avoid common "network error" / "failed to fetch" problems.

1) Provide Supabase credentials (required)
- Option A — runtime file (recommended): edit `supabase/config.js` and replace the placeholders:

  ```js
  window.SUPABASE_CONFIG = {
    SUPABASE_URL: 'https://YOUR_PROJECT.supabase.co',
    SUPABASE_ANON_KEY: 'YOUR_ANON_KEY'
  };
  ```

- Option B — meta tags: add these inside the `<head>` of `index.html` when you host the site:

  ```html
  <meta name="supabase-url" content="https://YOUR_PROJECT.supabase.co">
  <meta name="supabase-anon-key" content="YOUR_ANON_KEY">
  ```

Notes:
- Do NOT commit your service_role key to the repo. The anon key is intended for client use.
- The app requires the keys to be available at runtime (the app loads `/supabase/config.js`).

2) Create database schema (run SQL)
- The SQL DDL files are in `sql-backup/` (`patients.sql`, `consultations.sql`, `profiles.sql`).
- Use the Supabase SQL editor (Dashboard → SQL) or psql to run these files to create the tables used by the app.

3) Row Level Security (RLS) and policies (examples)
- The app performs `auth.signUp`, `auth.signInWithPassword`, then `profiles.upsert` and normal CRUD on `patients` and `consultations`.
- Example minimal policies to allow the authenticated user to manage their profile and allow authenticated users to read/write patients/consultations while you test:

  ```sql
  -- enable RLS
  ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
  ALTER TABLE patients ENABLE ROW LEVEL SECURITY;
  ALTER TABLE consultations ENABLE ROW LEVEL SECURITY;

  -- allow the owner to insert/select their profile
  CREATE POLICY profiles_insert_own ON profiles FOR INSERT USING (auth.uid() = id);
  CREATE POLICY profiles_select ON profiles FOR SELECT USING (true);
  CREATE POLICY profiles_upsert_own ON profiles FOR UPDATE USING (auth.uid() = id);

  -- simple test policies (restrict later in production)
  CREATE POLICY patients_crud_auth ON patients FOR ALL USING (auth.role() = 'authenticated');
  CREATE POLICY consultations_crud_auth ON consultations FOR ALL USING (auth.role() = 'authenticated');
  ```

Important: these are permissive testing policies. For production, write finer-grained policies that check `profiles.role` or allow only specific roles (cashier/provider/pharmacy/admin) to perform certain actions.

4) Serve the site locally (avoid file://)
- The browser's `file://` protocol will cause "failed to fetch" errors. Use a local static server.

Example (from project root):

  Python 3 (recommended):
  ```bash
  python -m http.server 8000
  # then open http://localhost:8000
  ```

  Node (http-server):
  ```bash
  npx http-server -c-1 -p 8000
  ```

  Windows PowerShell helper:
  ```powershell
  ./serve.ps1
  ```

5) Common causes of network errors and how to avoid them
- Missing/placeholder `SUPABASE_URL` or `SUPABASE_ANON_KEY` — verify `supabase/config.js` or meta tags.
- Opening `index.html` with the browser directly (file://) — always use a local HTTP server.
- Browser CORS/CSP blocking on your static host — ensure your host serves files over HTTP(S) correctly.
- RLS policies blocking requests — check the Supabase Dashboard SQL editor logs and enable the minimal policies above to test.
- Console errors: open DevTools (F12) → Console and Network to inspect failing requests and full error messages.

6) Quick verification checklist
- Start local server and open the site.
- Confirm `supabase/config.js` has your keys and the console does NOT show the initial "Supabase config contains placeholder values" warning.
- Sign up a test user and confirm `profiles` upsert succeeds (inspect Network → response from Supabase).
- Try registering a patient — confirm inserts to `patients` and `consultations` succeed.

If you want, I can add a `deploy-to-supabase.md` with step-by-step screenshots, or generate safer RLS policy examples that enforce role checks for each table. Tell me which you'd like next.

## Environment variables and build-time usage

- For CI/build deployments you can set `SUPABASE_URL` and `SUPABASE_ANON_KEY` as environment variables. The updated `supabase/config.js` will prefer `process.env` at build/runtime when available.
- A sample file is included as `.env.example` — copy to `.env` and populate with your project values for local development (do not commit secrets).
- For quick testing without a build step, keep using the meta tags in `index.html` or edit `supabase/config.js` directly.
