# GymOS CRM

Standalone, private owner CRM for GymOS SaaS. Independent Neon PostgreSQL database and owner-only session authentication. No direct GymOS database mutation.

Modules: leads, pipeline, customers, subscription/license tracking, manual platform payments, tasks/follow-ups, dashboard, reports and CSV export.

Environment variables: `DATABASE_URL`, `CRM_OWNER_EMAIL`, `CRM_OWNER_PASSWORD`, `SESSION_SECRET`.

Run `npm install` and `npm run dev`. Never commit secrets.

Subscription/license records are tracking only until a secure GymOS API integration is implemented.
