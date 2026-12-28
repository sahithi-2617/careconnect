# CareConnect Patient Portal

A responsive appointment portal with Supabase email/password authentication and per-user appointment sync.

## Features
- Responsive doctor directory and appointment portal
- Supabase account registration, email confirmation, sign-in, and sign-out
- Appointments synced across signed-in devices
- Per-user row-level security for appointment records
- Prevents double-booking of the same doctor, date, and time

## Connect Supabase

1. Create a Supabase project at [supabase.com](https://supabase.com/).
2. In the project dashboard, copy the **Project URL** and public **publishable key** (or legacy **anon** key). Never put a `service_role` or secret key in this page.
3. In `index.html`, replace `PASTE_YOUR_SUPABASE_PROJECT_URL_HERE` and `PASTE_YOUR_SUPABASE_PUBLISHABLE_OR_ANON_KEY_HERE` with those values.
4. Open the Supabase **SQL Editor**, paste and run [`supabase-setup.sql`](supabase-setup.sql). This creates the appointments table, row-level security policies, a global active-slot constraint, and a safe availability function that returns slot times without patient details.
5. In **Authentication → URL Configuration**, add your local test URL and your GitHub Pages URL to the allowed redirect URLs. For local testing, use a local web server such as VS Code Live Server.
6. In **Authentication → Providers → Email**, enable email/password sign-up. Choose whether new users must confirm their email.
7. Publish `index.html`, `README.md`, and `supabase-setup.sql` to GitHub Pages. Sign up, confirm the email if required, then sign in and book a test appointment.

Supabase Auth handles password verification and session management. The browser uses only the public project key. Keep service-role and secret keys private.

## GitHub Pages

Upload the three project files to a GitHub repository. Enable **Settings → Pages → Deploy from a branch**, then select the `main` branch and `/(root)` folder. GitHub shows the live URL in the Pages settings; it usually follows `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

This portal is not configured for real clinical use. Before handling real patient data, get a privacy and security review for your jurisdiction and deployment, and configure secure access, retention, backups, and operational monitoring.
