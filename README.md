# Behavix 🔥

> AI-Powered User Behavior Analytics Platform

Behavix helps startups understand how their users interact with their products. Track every click, visit, and signup — then let AI tell you exactly what to do next.

**Inspired by Mixpanel & Amplitude. Built for startups who want powerful analytics without the price tag.**

## 🔗 Repositories

| Repo | Description |
|------|-------------|
| [behavix-backend](https://github.com/Ailesh69/behavix-backend) | FastAPI + PostgreSQL + Groq AI backend |
| [behavix-frontend](https://github.com/Ailesh69/behavix-frontend) | Next.js + Tailwind dashboard + landing page |

## 🚀 Live Demo
- **Frontend:** https://behavix.vercel.app
- **Backend API:** https://behavix-backend.onrender.com/docs

## ✨ Features
- Real-time event tracking (page visits, clicks, signups, feature usage)
- AI-generated insights via Groq LLaMA 3.3 70B
- Suspicious IP / fraud detection
- Beautiful analytics dashboard with charts
- Multi-tenant architecture — each company gets isolated data
- Simple integration — one API call from any framework

## 🛠️ Tech Stack
| Layer | Technology |
|-------|-----------|
| Backend | FastAPI, PostgreSQL, SQLAlchemy, Alembic |
| AI | Groq LLaMA 3.3 70B |
| Frontend | Next.js, TypeScript, Tailwind CSS |
| Charts | Recharts |
| Animations | Framer Motion |
| Auth | JWT + API Keys |
| DevOps | Docker, Render, Vercel |

## 📁 Architecture
```
behavix/
├── behavix-backend/     # FastAPI REST API
│   ├── app/
│   │   ├── routes/      # auth, events, analytics, insights
│   │   ├── models.py    # Company, Event, Session
│   │   ├── schemas.py   # Pydantic validation
│   │   ├── crud.py      # Database operations
│   │   └── auth.py      # JWT + API key auth
│   └── alembic/         # Database migrations
│
└── behavix-frontend/    # Next.js app
    └── src/app/
        ├── page.tsx         # Landing page
        ├── login/           # Company login
        ├── register/        # Company registration
        └── dashboard/       # Analytics dashboard
            ├── page.tsx     # Overview
            ├── insights/    # AI insights
            └── settings/    # API key management
```

## 🏃 Quick Start

1. Clone both repos
2. Set up backend — see [behavix-backend README](https://github.com/Ailesh69/behavix-backend)
3. Set up frontend — see [behavix-frontend README](https://github.com/Ailesh69/behavix-frontend)
4. Register your company and get your API key
5. Start sending events!

## 📊 How It Works
```
Your App → POST /events (X-API-Key) → Behavix Backend → PostgreSQL
                                                            ↓
                                              Analytics Aggregation
                                                            ↓
                                              Groq LLaMA AI Insights
                                                            ↓
                                              Behavix Dashboard ← Company
```

## 📝 License
MIT — Built by Ailesh Sharma