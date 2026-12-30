<div align="center">

# 🛡️ SatyaCheck

**AI-Powered Fake News & Disinformation Detection System**

*"Satya" means Truth in Sanskrit.*

[![CI](https://img.shields.io/github/actions/workflow/status/shivamrana200526-beep/Fake-News-Detection-System/ci.yml?branch=main&label=CI&logo=github)](https://github.com/shivamrana200526-beep/Fake-News-Detection-System/actions)
[![Node.js](https://img.shields.io/badge/Node.js-20+-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[Features](#-features) • [Architecture](#-architecture) • [Quick Start](#-quick-start) • [API Reference](#-api-reference) • [Deployment](#-deployment)

</div>

---

SatyaCheck is a full-stack misinformation verification platform that evaluates whether a news article, claim, URL, or social media post is **Real**, **Fake**, or **Misleading**. It uses a **3-tier AI resilience pipeline**—local **Ollama** inference, automatic zero-key cloud fallback (**pollinations.ai**), and a deterministic offline heuristic engine—so verification always works, locally or in serverless production.

---

## ✨ Features

| Capability | Description |
| :--- | :--- |
| 🔍 **AI Fact-Check** | Analyze raw text, headlines, URLs, or images to receive a verdict, confidence score, and manipulation index. |
| 💬 **Forensic AI Chat** | Server-Sent Events (SSE) streaming assistant for interactive follow-up verification. |
| 📊 **Source Credibility** | Domain-level media bias and reliability scoring. |
| 📰 **Trending Misinformation** | Curated feed of currently circulating false and misleading claims. |
| 🧠 **Media Literacy Quiz** | Daily 10-question interactive quiz to build disinformation-spotting skills. |
| 🔐 **Authentication** | Email/password registration and login plus optional Google Sign-In via Firebase. |
| 📈 **Analysis History** | Persistent history and aggregate verdict statistics (`Real`, `Fake`, `Misleading`). |

---

## 🏛️ Architecture

```mermaid
flowchart LR
    UI["React 19 + Vite\n(frontend-js)"] -->|"REST / SSE"| API["Express 5 API\n(artifacts/api-server)"]
    API -->|"Tier 1 (Local)"| Ollama["Ollama\n(llama3.2:1b)"]
    API -->|"Tier 2 (Cloud Fallback)"| Cloud["pollinations.ai\n(Zero-Key Cloud)"]
    API -->|"Tier 3 (Offline)"| Heuristics["Built-in Heuristics"]
    API -->|"Optional"| DB["PostgreSQL / Drizzle\n(or JSON storage)"]
```

### 3-Tier AI Verification Pipeline

| Tier | Provider | Behavior |
| :--- | :--- | :--- |
| **Tier 1** | **Ollama** (local) | Runs `llama3.2:1b` locally with a 4-second timeout for private, zero-cost inference. |
| **Tier 2** | **pollinations.ai** (cloud) | Automatic zero-API-key cloud fallback (ideal for Vercel serverless deployments). |
| **Tier 3** | **Built-in Heuristics** | Pure JavaScript offline fallback using verified fact patterns. |

---

## 📁 Project Structure

```text
Fake-News-Detection-System/
├── .github/workflows/ci.yml     # GitHub Actions CI (test & build)
├── api/index.js                 # Vercel serverless entry point
├── artifacts/
│   └── api-server/              # Express 5 REST + SSE backend
│       ├── build.mjs            # esbuild production bundler
│       └── src/
│           ├── app.js           # Express app, CORS, static serving
│           ├── index.js         # Server entry point
│           ├── lib/             # 3-tier AI service, URL scraper, logger
│           └── routes/          # auth, users, health, analyze, chat, credibility, trending, quiz
├── frontend-js/                 # React 19 + Vite + Tailwind CSS v4 frontend
│   └── src/
│       ├── __tests__/           # Vitest unit tests
│       ├── components/          # Layout and Radix/shadcn UI primitives
│       ├── contexts/            # AuthContext (Firebase + session state)
│       ├── hooks/               # Custom React hooks
│       ├── lib/                 # Utilities and Firebase init
│       └── pages/               # Home, Detect, Chat, Dashboard, History, Credibility, Trending, Quiz
├── lib/db/                      # Drizzle ORM schema & PostgreSQL client
├── .env.example                 # Environment variable template
├── pnpm-workspace.yaml          # pnpm workspace definition
├── setup-and-run.ps1            # One-command Windows launcher
└── vercel.json                  # Vercel deployment & rewrite config
```

---

## 🚀 Quick Start

### Prerequisites

| Requirement | Version | Notes |
| :--- | :--- | :--- |
| **Node.js** | `20+` | Required ([nodejs.org](https://nodejs.org/)) |
| **pnpm** | `8+` | Required for root workspace (`npm install -g pnpm`) |
| **Ollama** | Latest | *Optional* — local AI ([ollama.com](https://ollama.com/download)); falls back automatically if absent |

### Option A: One-Command Launcher (Windows)

```powershell
powershell -ExecutionPolicy Bypass -File setup-and-run.ps1
```

### Option B: Manual Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/shivamrana200526-beep/Fake-News-Detection-System.git
   cd Fake-News-Detection-System
   ```

2. **Configure environment variables**
   ```bash
   cp .env.example .env
   ```

3. **Install dependencies**
   ```bash
   pnpm install
   npm --prefix frontend-js install
   ```

4. **Pull the local AI model *(optional)***
   ```bash
   ollama pull llama3.2:1b
   ```

5. **Run in development**
   ```bash
   npm run dev
   ```
   - Frontend: `http://localhost:5173`
   - Backend API: `http://localhost:3000` (health check: `GET /api/healthz`)

### Testing & Building

```bash
npm test       # Run Vitest unit tests (frontend-js)
npm run build  # Build backend bundle (esbuild) and frontend bundle (Vite)
```

---

## 🔌 API Reference

### Authentication

| Method | Endpoint | Description | Auth |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Register with email & password | Public |
| `POST` | `/api/auth/login` | Sign in with email & password | Public |
| `POST` | `/api/auth/google` | Sign in / register via Google | Public |
| `GET` | `/api/auth/me` | Retrieve current session user | Bearer Token |
| `POST` | `/api/auth/forgot-password` | Request password reset | Public |

### Verification & Features

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/healthz` | Server health check |
| `POST` | `/api/analyze` | Run AI fact-check (`{ content, type }`) |
| `GET` | `/api/history` | Retrieve past analysis results |
| `GET` | `/api/stats` | Aggregate verdict statistics |
| `POST` | `/api/chat` | Streaming forensic AI chat (SSE) |
| `POST` | `/api/credibility` | Source domain credibility rating (`{ source }`) |
| `GET` | `/api/trending` | Trending misinformation stories |
| `GET` | `/api/quiz` | Daily media literacy quiz |

<details>
<summary>Example: Fact-Check Request & Response</summary>

```bash
curl -X POST http://localhost:3000/api/analyze \
  -H "Content-Type: application/json" \
  -d '{"content": "Drinking bleach cures COVID-19", "type": "text"}'
```

```json
{
  "prediction": "Fake",
  "confidence": 100,
  "explanation": "Bleach is a toxic chemical. Ingesting it is life-threatening and does not cure any disease.",
  "keywords": ["health", "misinformation"],
  "manipulationScore": 85
}
```

</details>

---

## ⚙️ Environment Variables

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `PORT` | No | `3000` | Backend HTTP port |
| `NODE_ENV` | No | `development` | `development` or `production` |
| `OLLAMA_BASE_URL` | No | `http://127.0.0.1:11434/v1` | Ollama OpenAI-compatible base URL |
| `OLLAMA_MODEL` | No | `llama3.2:1b` | Local Ollama model identifier |
| `DATABASE_URL` | No | — | PostgreSQL URL (falls back to JSON storage if omitted) |

---

## 🔒 Security

- Passwords hashed using `crypto.scryptSync` with a unique per-user random salt.
- Constant-time password verification via `crypto.timingSafeEqual`.
- Cryptographically secure session tokens (`crypto.randomBytes(32)`).
- Sensitive fields (`passwordHash`, `token`) stripped from all API responses via `sanitizeUser()`.
- Protected user endpoints require a valid Bearer token; forgot-password responses prevent email enumeration.

---

## 🌐 Deployment

### Vercel

1. Import this repository at [vercel.com](https://vercel.com).
2. Vercel automatically reads `vercel.json` to build `frontend-js/`, route `/api/*` to `api/index.js`, and serve the SPA.
3. Add `DATABASE_URL` in project settings if using external PostgreSQL; AI verification automatically uses the cloud fallback.

---

## 📄 License

Licensed under the [MIT License](LICENSE).
