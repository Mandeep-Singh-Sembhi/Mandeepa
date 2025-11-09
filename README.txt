# mandeepa-n8n (Render + Neon) — Ready-to-Deploy

WARNING: This package CONTAINS PLAINTEXT CREDENTIALS (admin password and database password).
Only share this ZIP with people you trust and never publish it to a public repository.

Files:
- Dockerfile
- render.yaml
- .env

How to deploy:
1. Create a GitHub repo and put these files in the repo, or upload the files directly when creating a new Render service.
2. Go to https://dashboard.render.com → New → Web Service
   - Connect the GitHub repo (or use manual deploy)
   - Render will detect the Dockerfile
   - Choose Docker, plan = Free (or another plan)
3. Deploy. Logs will show "Migrations complete" once the DB connection and migrations succeed.

Credentials included (DO NOT SHARE PUBLICLY):
- n8n admin user: Mandeepa
- n8n admin password: Mann@123

- Neon host: ep-empty-waterfall-a1ja0lc3-pooler.ap-southeast-1.aws.neon.tech
- Neon user: neondb_owner
- Neon password: npg_ZTm9hJpyGg1o
- Neon database: neondb

Recommended immediate security steps after first successful deploy:
- Rotate the Neon DB password in the Neon dashboard.
- Optional: create a limited DB user (grant only the required rights) and replace the owner credentials with that limited user in render variables.
- Move secrets to Render's Environment Variables UI (Render encrypts env vars). Remove them from repo after adding them to Render UI.
- If you accidentally pushed secrets, rotate passwords and purge them from Git history (use git filter-repo or BFG).

Generated encryption key (used in files):
b49e09afb2b4d400c46622cf24260ee0
