# Cupping Hub

A coffee cupping data collection and analysis application. Administrators manage
events, users, participants, and samples; Q graders record scores; head judges
review and adjudicate results; and farmers can view their samples and results.
The application also includes public reporting and optional Claude-powered
sample analysis.

## Technology

- Frontend: React 19, TypeScript, Vite, React Router, and Recharts.
- Backend: Node.js, Express, and Prisma.
- Database and authentication: PostgreSQL and Supabase.
- Integrations: SendGrid for invitation email and Anthropic Claude for sample analysis.

Dependencies are defined in [package.json](package.json). Install a Node.js
version supported by Vite 7 (Node.js 20.19+ or 22.12+) and npm. You will also
need a PostgreSQL database and a Supabase project. SendGrid and Anthropic
accounts are needed for their respective features.

## Configuration

Create a root `.env` file for the backend and Prisma. Use your own values; do
not commit the file or share secrets.

```dotenv
DATABASE_URL=your-postgresql-connection-string
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_KEY=your-supabase-service-role-key
SUPABASE_ANON_KEY=your-supabase-anon-key
JWT_SECRET=your-long-random-secret
CLAUDE_API_KEY=your-anthropic-api-key
SENDGRID_API_KEY=your-sendgrid-api-key
EMAIL_FROM=your-verified-sender@example.com
APP_URL=http://localhost:5173
FRONTEND_URL=http://localhost:5173
```

The server explicitly requires `SUPABASE_URL`, `SUPABASE_SERVICE_KEY`, and
`JWT_SECRET` at startup. `DATABASE_URL` is needed for database operations;
`SUPABASE_ANON_KEY` is recommended for the public Supabase client on the
backend. `CLAUDE_API_KEY` configures the Claude SDK and is needed for AI
analysis. Without `SENDGRID_API_KEY`, invitation emails are skipped.
`EMAIL_FROM` must be verified with SendGrid; `APP_URL` supplies the login link
in user-creation invitations. `FRONTEND_URL` is the frontend origin allowed by
the backend's CORS configuration. See [EMAIL_SETUP.md](EMAIL_SETUP.md) for
sender verification and troubleshooting.

For the Vite frontend, create `.env.local`:

```dotenv
VITE_BACKEND_URL=http://localhost:5001
```

Vite embeds frontend variables at build time. Never put service-role keys,
database credentials, or other secrets in frontend variables.

**Known frontend configuration limitation:** [supabaseClient.ts](components/auth/supabaseClient.ts)
reads `process.env.NEXT_PUBLIC_SUPABASE_URL` and
`process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY`, while the current
[vite.config.ts](vite.config.ts) does not expose those values. The client may
fail to initialize until the frontend configuration is corrected. The
`VITE_SUPABASE_*` settings in the existing Render blueprint do not by themselves
configure that client.

## Local Development

1. Install dependencies:

   ```bash
   npm install
   npx prisma generate
   ```

2. Set the environment variables above and prepare a compatible PostgreSQL
   database. The current Prisma schema uses PostgreSQL, but the migration
   history under `prisma/migrations` includes SQLite-specific SQL. Review and
   reconcile the migration history before applying it to a new or existing
   PostgreSQL database; do not blindly reset a database containing data.
3. Start the backend in one terminal:

   ```bash
   node server.js
   ```

   It listens on `PORT`, or `5001` by default.
4. Start the frontend in another terminal:

   ```bash
   npm run dev
   ```

   Open `http://localhost:5173`. The frontend and backend must both be running.

Other scripts: `npm run build` builds the frontend into `dist/`; `npm run
preview` previews that build on port 4173; and `npm start` serves the built
frontend using `frontend-server.mjs`. `npm start` does **not** start the API.

## Deployment

Deploy the backend and frontend separately, or use equivalent services on your
hosting platform. The repository includes Render and Railway configuration,
but dashboard settings and deployed URLs should be verified for your project.

1. Provision PostgreSQL and Supabase, and resolve the migration compatibility
   issue above before applying schema changes. Back up existing data first.
2. Configure a Node backend service with `npm install && npx prisma generate`
   as its build command and `node server.js` as its start command. Set the
   backend variables from the Configuration section, with production values;
   set `NODE_ENV=production` and let the host supply `PORT`.
3. Configure the frontend to build with `npm install && npm run build`, publish
   `dist/`, and set `VITE_BACKEND_URL` to the public backend URL before the
   build. For a Node web service, use `npm start` after building. A static host
   must route application paths to `index.html`; [public/_redirects](public/_redirects)
   provides a fallback for compatible hosts.
4. Set backend `FRONTEND_URL` to the exact public frontend origin, without a
   trailing slash, and `APP_URL` to the frontend URL. Redeploy after changing
   environment variables. Address the frontend Supabase limitation above
   before relying on its authentication flows.
5. Test login, database access, invitation delivery, and AI analysis as
   applicable. SendGrid accepting an email does not guarantee inbox delivery.

The existing [render.yaml](render.yaml) contains placeholder or older settings,
including Nodemailer variables; review it before using the blueprint. The
[railway.json](railway.json) start command runs the backend.

## Project Layout

- [App.tsx](App.tsx): application routing and shared dashboard state.
- [components](components): authentication, role dashboards, administration,
  reports, and UI components.
- [server.js](server.js): Express API, authentication, email, and AI integration.
- [prisma/schema.prisma](prisma/schema.prisma): database schema.
- [utils/api.ts](utils/api.ts): frontend backend URL configuration.
- [EMAIL_SETUP.md](EMAIL_SETUP.md): SendGrid setup and troubleshooting.