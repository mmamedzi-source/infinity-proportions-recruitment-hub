# Infinity Proportions Recruitment Hub — CV & Talent Management Portal

A deployable React + Supabase recruitment portal with:
- Public candidate registration and CV upload (PDF/DOC/DOCX, 10 MB max).
- Private administrator sign-in.
- Admin dashboard with candidate, expertise and qualification summaries.
- Candidate search/filter and signed CV download links.
- Database row-level security and a private CV storage bucket.

## 1. Requirements
- Node.js 18.18+ (Node 20 LTS recommended)
- A Supabase project

## 2. Configure Supabase
1. Create a project at https://supabase.com.
2. Open **SQL Editor**, paste all of `supabase/schema.sql`, and run it.
3. In **Project Settings → API**, copy the Project URL and anon/public key.
4. Copy `.env.example` to `.env` in the project root and fill in:
   ```
   VITE_SUPABASE_URL=https://YOUR-PROJECT.supabase.co
   VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
   ```
   The anon key is intended for browser use; never put a service-role key in this app.
5. In **Authentication → Providers**, enable Email. For a production deployment, configure SMTP and email confirmation.
6. In **Authentication → Users**, create your administrator user with your own email and a strong password. Copy its user UUID.
7. In SQL Editor, run:
   ```
   insert into public.admin_users(user_id) values ('PASTE-ADMIN-USER-UUID');
   ```
   Only users explicitly added to `admin_users` can access the dashboard and CV files.

## 3. Run locally
```bash
npm install
npm run dev
```
Open the local URL printed by Vite (usually http://localhost:5173).

## 4. Build for hosting
```bash
npm run build
```
Deploy the generated `dist/` folder to Vercel, Netlify, Cloudflare Pages or another static host. Set the two `VITE_SUPABASE_*` environment variables in the hosting provider's project settings and redeploy. Configure the host's SPA fallback to serve `index.html` for app routes (the current app uses client-side page state, so no custom routes are required).

## 5. Important production safeguards
- Add a privacy notice and a documented POPIA process before collecting real candidate data.
- Use a verified SMTP provider and enable email confirmation / appropriate authentication protections.
- Consider CAPTCHA or a rate-limited server-side intake endpoint to reduce automated spam. Public profile insertion and CV upload are enabled by design; the current SQL policies do not provide CAPTCHA or rate limiting.
- Consider malware scanning for uploaded documents before staff download them.
- Define retention periods, candidate consent wording, access procedures and deletion workflows.
- Back up the Supabase database and storage according to your operational needs.
- The app deliberately does not expose a service-role key in the browser.
- Public users can submit but cannot list or retrieve candidate profiles. CVs are stored in a private bucket and downloads are time-limited signed URLs.

## 6. Current scope
The app includes candidate submission, admin login, dashboard metrics, expertise and qualification directories, filtering, candidate profile details and CV downloads. It does not yet include candidate self-service accounts, automated CV parsing, interview scheduling, email notifications, bulk exports or multi-tenant organisations.
