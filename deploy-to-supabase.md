Deploy to Supabase Static Site & Database

This document explains the minimal steps to host the site on Supabase Static Sites and prepare the database (quick, safe, test-friendly).

1) Prepare runtime config
- Edit `supabase/config.js` and replace placeholders with your project values:

```js
window.SUPABASE_CONFIG = {
  SUPABASE_URL: 'https://YOUR_PROJECT.supabase.co',
  SUPABASE_ANON_KEY: 'YOUR_ANON_KEY'
};
```

- Alternatively add meta tags to `index.html` head (if you prefer not to commit `config.js`):

```html
<meta name="supabase-url" content="https://YOUR_PROJECT.supabase.co">
<meta name="supabase-anon-key" content="YOUR_ANON_KEY">
```

2) Create DB schema
- Open Supabase Dashboard → SQL Editor, and run the SQL files in `sql-backup/` in this order:
  1. `profiles.sql`
  2. `patients.sql`
  3. `consultations.sql`

3) Minimal RLS policies for testing
- Use permissive policies only for quick testing. Harden them later for production.

```sql
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
CREATE POLICY profiles_insert_own ON profiles FOR INSERT USING (auth.uid() = id);
CREATE POLICY profiles_select ON profiles FOR SELECT USING (true);
CREATE POLICY profiles_upsert_own ON profiles FOR UPDATE USING (auth.uid() = id);

ALTER TABLE patients ENABLE ROW LEVEL SECURITY;
CREATE POLICY patients_crud_auth ON patients FOR ALL USING (auth.role() = 'authenticated');

ALTER TABLE consultations ENABLE ROW LEVEL SECURITY;
CREATE POLICY consultations_crud_auth ON consultations FOR ALL USING (auth.role() = 'authenticated');
```

4) Deploy static site
- In Supabase Dashboard → Static Sites, create a new site and upload the repo files (or connect via GitHub).
- Ensure `supabase/config.js` is present in the published files and contains the anon key and URL.

5) Verify
- Open the deployed site in a browser.
- Use DevTools (Console & Network) to check for failed requests.
- Run these checks locally before deploying:

```bash
# From repo root
python -m http.server 8000
# Open http://localhost:8000
```

If you see `Supabase config contains placeholder values` in console, replace placeholders in `supabase/config.js`.

6) Notes & troubleshooting
- Do not commit service_role key.
- If `upsert` into `profiles` fails, check RLS policies and the SQL logs in Supabase Dashboard.
- If the app shows network errors when hosted, confirm that `SUPABASE_URL` is correct and that the site is served over HTTPS if your project URL is HTTPS.

If you want, I can create a small `deploy` script or GitHub Actions workflow to publish to Supabase automatically.