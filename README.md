# RailRover — Train Ticket Booking System

Full-stack railway booking platform: React + TypeScript frontend, Node.js/Express
REST API with Prisma + PostgreSQL, and an MCP server exposing booking tools to
LLM clients. Live deployments:

- Frontend: https://train-ticket-booking-system-zp43.vercel.app
- Backend: https://train-ticket-booking-system-sigma.vercel.app (`GET /health` → `{"status":"ok"}`)

> Database dumps, archives, logs, and any file containing credentials are
> **not** in this repo (see `.gitignore`). If you find a connection string
> anywhere, treat it as compromised and rotate it.

## Features (verified in code)

- **Auth** — JWT register/login with bcrypt hashing (`backend/routes/auth.js`)
- **Train search** — direct origin→destination trains plus indirect trains that
  stop at both stations (schedule self-join), enriched with stop times and
  latest `PricingHistory` per class (`backend/routes/trains.js`)
- **Booking** — create/list/get/cancel bookings; creation runs in a Prisma
  transaction that also increments loyalty points and booking count
  (`backend/routes/bookings.js`). Note: fare is a demo base price in code —
  search shows real `PricingHistory` rows, booking does not yet price from them.
- **Profile & stats** — profile read/update, booking stats (`backend/routes/users.js`)
- **Analytics API** (authenticated) — `/api/analytics/revenue|occupancy|popular-routes|train-performance`
- **AI assistant** — Gemini chat in the frontend (`frontend/components/GeminiAssistant.tsx`),
  key via `VITE_GEMINI_API_KEY`
- **MCP server** — `POST/GET /mcp` (`backend/mcp.js`, Streamable HTTP transport).
  Public tools (no token): `search_trains`, `get_train`, `search_stations`.
  User tools (Bearer JWT required, scoped to the caller): `get_my_profile`,
  `get_my_bookings`, `get_my_booking`, `cancel_my_booking`.

All `/api/*` routes are rate-limited to 100 requests / 15 min per IP
(`backend/server.js`); responses use Helmet security headers and CORS allow-list.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 18, TypeScript, Vite, React Router 6, lucide-react |
| Backend | Node.js, Express 4, helmet, morgan, express-rate-limit, zod |
| Database | PostgreSQL via Prisma 5 (`backend/prisma/schema.prisma`: Station, Train, TrainSchedule, User, UserProfile, Booking, SeatOccupancy, PricingHistory) |
| Auth | JWT + bcryptjs |
| AI / MCP | Google Gemini (`@google/genai`); MCP via `@modelcontextprotocol/sdk`, Streamable HTTP |
| Deploy | Vercel (frontend + backend); Docker Compose for local Postgres+backend+frontend |

(`backend/schema.prisma.` with a trailing dot is a stale older schema — ignore it;
the active schema is `backend/prisma/schema.prisma`.)

## Local development

Prerequisites: Node.js 18+, PostgreSQL (or Supabase).

```bash
# Backend — http://localhost:3001
cd backend
cp ../.env.example .env   # DATABASE_URL, DIRECT_URL, JWT_SECRET, CORS_ORIGIN, PORT
npm install
npm run dev

# Frontend — http://localhost:3000
cd ../frontend
cp .env.example .env      # VITE_API_URL, VITE_GEMINI_API_KEY
npm install
npm run dev
```

Docker (Postgres + backend + frontend only):

```bash
docker compose up --build
```

No automated tests are wired up (`backend/package.json` test script is a
placeholder); CI (`.github/workflows/ci.yml`) installs deps and builds the frontend.

## Environment variables

| Variable | Where | Purpose |
|---|---|---|
| `DATABASE_URL` | backend | Postgres connection (pooled) |
| `DIRECT_URL` | backend | Direct URL for Prisma migrations |
| `JWT_SECRET` | backend | JWT signing secret — rotate, never commit |
| `PORT` | backend | Default `3001` |
| `CORS_ORIGIN` | backend | Comma-separated allowed frontend origins |
| `VITE_API_URL` | frontend | Backend base URL |
| `VITE_GEMINI_API_KEY` | frontend | Gemini key for the assistant |

## API summary

Auth: `POST /api/auth/register|login`, `GET /api/auth/me` (Bearer).
Trains (public): `GET /api/trains`, `GET /api/trains/search?from=&to=`,
`GET /api/trains/:number`, `GET /api/trains/:number/schedule`.
Stations (public): `GET /api/stations`, `GET /api/stations/:code`,
`GET /api/stations/:code/trains`.
Schedules (public): `GET /api/schedules`, `/api/schedules/train/:number`,
`/api/schedules/station/:code`.
Bookings (Bearer): `POST /api/bookings`, `GET /api/bookings[/:id]`,
`PATCH /api/bookings/:id/cancel`.
Users (Bearer): `GET|PATCH /api/users/profile`, `GET /api/users/bookings/stats`.
Analytics (Bearer): `GET /api/analytics/revenue|occupancy|popular-routes|train-performance`.
Health: `GET /health`. MCP: `POST|GET /mcp`.

## Project structure

```
frontend/   React SPA (components/, contexts/, services/api.ts, services/geminiService.ts)
backend/    Express API (server.js, routes/, middleware/, lib/prisma.js, mcp.js, prisma/)
analytics/  Standalone Python Kafka/Postgres analytics experiment (analytics/main.py)
docker-compose.yml
```

## License

ISC (per `backend/package.json`; no LICENSE file in repo yet).
