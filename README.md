# CampusConnect School Portal

A static school portal demo: sign in / register, one-time email code step, password reset, and role-based dashboards.

## Deploy to Vercel via GitHub
1. Create a new GitHub repository and upload these files (index.html, vercel.json, .gitignore, README.md) to the repo root.
2. On vercel.com choose Add New > Project and import the repository.
3. Framework Preset: Other. Leave Build Command and Output Directory empty. Click Deploy.
4. Every push to the main branch redeploys automatically.

## Important
This is a front-end demo. Accounts are stored in each visitor's browser (localStorage) and the one-time code is shown on screen instead of being emailed. For real use, add a backend (e.g. Supabase or Firebase Auth) and an email service such as Resend.
