# Behavix

A minimal product-analytics service. Behavix is one HTTP endpoint for events,
one dashboard that reads the last 30 days, and an LLM that writes a short
analysis of your own data on request. No SDK, no cookie banner, no funnels.

## Links

- **Landing** — https://behavix.vercel.app
- **Live demo shop** — https://behavix.vercel.app/demo (fake store wired to the real API; every click fires an event)
- **Backend API** — https://behavix-backend.onrender.com/docs
- **Frontend repo** — https://github.com/Ailesh69/behavix-frontend
- **Backend repo** — https://github.com/Ailesh69/behavix-backend

## How it works

```
Your app ──POST /events (X-API-Key)──► Behavix backend ──► PostgreSQL
                                             │
                                             ├─► aggregates (overview, trends, top pages/buttons/features, suspicious IPs)
                                             │
                                             └─► Groq openai/gpt-oss-120b ──► short written analysis on request
                                                                                     │
                                             Dashboard (JWT) ◄────────────────────────┘
```

Four event types, enforced server-side: `page_visit`, `button_click`,
`feature_usage`, `signup`. Each event takes an optional `page_url`,
`button_id`, `feature_name`, `user_id`, `ip_address` and `metadata`.

## Repositories

| Repo | What's inside |
|------|---------------|
| [behavix-backend](https://github.com/Ailesh69/behavix-backend) | FastAPI, SQLAlchemy, Alembic, PostgreSQL. Routes: `auth`, `company`, `events`, `analytics`, `insights`, `demo`. |
| [behavix-frontend](https://github.com/Ailesh69/behavix-frontend) | Next.js 16 app router, TypeScript, Tailwind. Landing, auth, dashboard, insights, settings, demo shop. |

## Recent changes

- **Frontend redesign.** Dark editorial direction (Inter + JetBrains Mono, hairline surfaces, mono numerals). Fake metrics, invented domains, non-existent pricing tiers and plan selectors removed. `PRODUCT.md` and `DESIGN.md` record the system.
- **Multi-language code examples on the landing.** One tabbed snippet: JavaScript, Python, Java, C — each calls the real backend URL with the real API-key format.
- **`/demo` shop.** A made-up catalogue (4 categories, 24 products, real photos) wired to the production Behavix API. Every page view, click and signup on the shop is a real event in a public demo workspace, visible on `/demo/dashboard`.
- **Written analysis.** Switched from `llama-3.3-70b-versatile` (retired on Groq) to `openai/gpt-oss-120b`.
- **Hardening.** Rate limits, request-body size limits, JWT via PyJWT, and alembic migrations run before the server starts.

## Tech

| Layer | Stack |
|-------|-------|
| Backend | FastAPI, SQLAlchemy, Alembic, PostgreSQL |
| Auth | JWT for the dashboard, 64-char API key for the `/events` endpoint |
| LLM | Groq `openai/gpt-oss-120b`, called only on demand from `/insights` |
| Frontend | Next.js 16 (App Router, Turbopack), TypeScript, Tailwind |
| Charts | Recharts |
| Motion | Framer Motion |
| Hosting | Backend on Render, frontend on Vercel |

## Repo layout

```
behavix-backend/
├── alembic/versions/              migrations
├── app/
│   ├── routes/                    auth, company, events, analytics, insights, demo
│   ├── auth.py                    JWT + API-key dependencies
│   ├── crud.py                    database operations
│   ├── db.py                      SQLAlchemy engine/session
│   ├── limiter.py                 slowapi rate limits
│   ├── main.py                    FastAPI app + body-size middleware
│   ├── models.py                  Company, Event, Sessions
│   └── schemas.py                 pydantic request/response
├── scripts/simulate_traffic.py    hourly demo traffic (GitHub Actions)
├── tests/test_security.py
├── Dockerfile · docker-compose.yml
└── requirements.txt

behavix-frontend/
├── public/                         static assets
├── src/
│   ├── app/
│   │   ├── dashboard/
│   │   │   ├── insights/           written analysis
│   │   │   ├── settings/           workspace + API key
│   │   │   └── page.tsx            overview, trends, top-N, suspicious IPs
│   │   ├── demo/
│   │   │   ├── pricing/, products/, signup/
│   │   │   ├── catalog.ts          24 products, 4 categories, real photos
│   │   │   ├── page.tsx            category shop
│   │   │   └── track.ts            thin fetch wrapper for /events
│   │   ├── login/, register/       auth
│   │   ├── layout.tsx
│   │   └── page.tsx                landing + tabbed code snippet
│   └── components/                 Auth, Logo, Motion
├── DESIGN.md                       visual system
├── PRODUCT.md                      product truth
└── next.config.ts
```

## Quick start

1. Clone both repos.
2. Backend — see [behavix-backend/README](https://github.com/Ailesh69/behavix-backend) for environment variables and `alembic upgrade head`.
3. Frontend — `npm install && npm run dev`. Set `NEXT_PUBLIC_API_URL` if you're pointing at a local backend.
4. Register a workspace at `/register`. Copy the API key from `/dashboard/settings`.
5. POST an event to `/events` with that key.

## License

MIT. Built by Ailesh Sharma.
