# Portfolio demo deployment

Prepared configuration; not yet a fully working public deployment.

- Customer frontend: Vercel root directory `client/customer`, framework Next.js.
- Staff POS and manager apps remain separate; do not publish them without checking access control.
- Backend: Render Free blueprint `render.yaml`, root `server`.
- Database: PostgreSQL. A Neon Free resource named `guitarhub-demo-db` has been provisioned through Vercel; it is not yet connected to this backend.
- Redis is required for refresh tokens, OTP and payment sessions. Configure a free Redis instance with `REDIS_URL` before starting the backend.
- Frontend: `NEXT_PUBLIC_API_URL` is the backend HTTPS origin without `/api`; `NEXT_PUBLIC_SOCKET_URL` is its WebSocket origin.
- Backend: set `DATABASE_URL`, `REDIS_URL`, `CLIENT_ORIGINS`, `CUSTOMER_APP_URL`, `APP_BASE_URL` and strong JWT secrets. Never commit actual secrets.
- Database migrations are applied during deployment. Seed sample data only after verifying the destination is the new demo database.
- Mail, OAuth, Cloudinary and online payments need provider credentials; keep real payment processing disabled for the demo.

Free services can sleep or exhaust their quota. Never upgrade automatically or provision a paid resource.
