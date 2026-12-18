# SecureFlow

SecureFlow is a local-first application security findings dashboard built with React, Express, and SQLite. It includes a responsive overview, finding search/filtering, status updates, and an admin sign-in.

## Run locally

Requirements: Node.js 20.6+ and npm.

1. Copy `.env.example` to `.env`.
2. Set `ADMIN_EMAIL` and a unique `ADMIN_PASSWORD` of at least 14 characters.
3. Run `npm install`.
4. Run `npm run dev` and open the Vite URL shown in the terminal (default `http://127.0.0.1:5173`).

SQLite creates `data/secureflow.sqlite` on first start. The initial findings are sample records and can be edited or deleted. The first configured administrator is created on initial database setup; changing the environment password later does not reset an existing account.

If sign-in fails after changing the credentials in `.env`, stop the app with Ctrl+C and run `npm run reset-admin`, then start it again with `npm run dev`. This updates the admin email/password from `.env`, revokes existing sessions, and preserves findings.

For a production build, run `npm run build`, set `NODE_ENV=production` and `APP_ORIGIN` to the exact HTTPS origin serving the UI, then run `npm start`. Production cookies are marked `Secure`; TLS termination, backups, database permissions, and deployment-level rate limits remain deployment responsibilities. Bind the service behind an HTTPS reverse proxy before exposing it publicly.

## Security and reliability notes

- Passwords are stored as salted scrypt hashes. Session IDs are random, stored in the database only as SHA-256 digests, expire after eight hours, and use HttpOnly/SameSite cookies; production also enables Secure.
- Mutating API requests require a session-bound CSRF token and reject mismatched browser origins. Sign-in attempts are rate limited.
- API bodies, query filters, and finding fields are bounded and validated with Zod. SQL uses prepared statements; dynamic update columns come only from the fixed validation schema.
- React renders untrusted finding text as text (no HTML injection). Helmet supplies security headers and a content security policy. Uploads are intentionally not supported.
- SQLite uses WAL, foreign keys, busy timeout, and indexes for session expiry and common finding queries. API responses are not cached; static build assets can be cached.
- Logs include request method, path, status, and duration, but exclude request bodies, passwords, cookies, and CSRF tokens. Errors returned to clients do not expose stack traces.
- This is a starter application, not a substitute for an authorized assessment of a production system. Add account recovery, MFA, audit retention, backups, monitoring, and organizational access controls before production use.
