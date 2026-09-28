# Welcome to the Meta IITGN Wiki 🏛️

**Meta IITGN** is the unified community knowledge base, campus wiki, and resource platform for IIT Gandhinagar.

This wiki provides high-level architectural documentation, developer setup guides, database schemas, and contribution standards for developers working on the platform.

---

## ⚡ Quick Navigation

| Guide | Description |
|---|---|
| **[Frontend Setup](Setup-Frontend)** | Setup the Next.js 15 web client, Tailwind themes, and environment variables. |
| **[Backend Setup](Setup-Backend)** | Setup the Express 5 API, Prisma ORM, PostgreSQL connection, and JWT authentication. |
| **[How to Contribute](How-to-contribute)** | Step-by-step contribution flow, branch naming, Conventional Commits, and PR submission. |
| **[Page Merge & Edit Strategy](Updated-Page-Merge-Strategy)** | Detailed deep-dive on optimistic locking, draft approvals, and version-controlled edits. |
| **[Database Schema](Schema)** | Full PostgreSQL relational schema definitions and table structures. |
| **[Common SQL Queries](DB-Queries)** | SQL reference for auth, live page queries, drafts, approvals, bookmarks, and audits. |

---

## 🏗️ Project Architecture

Meta IITGN is organized as a monorepo with two independent services:

```text
meta-iitgn/
├── frontend/             # Next.js 15 (App Router), React 19, Tailwind CSS
├── backend/              # Express 5 REST API, Prisma ORM, PostgreSQL
└── docker-compose.yml    # Full-stack Docker container orchestration
```

### 1. Backend (`backend/`)
- Pure JSON stateless REST API mounted under `/api/v1/`.
- Uses Prisma ORM connected to PostgreSQL / Supabase.
- Standardized response envelopes:
  - **Success**: `{ "success": true, "data": { ... } }`
  - **Error**: `{ "success": false, "error": { "code": "...", "message": "..." } }`
- JWT authentication passed via `Authorization: Bearer <token>` or HTTP-only cookies.

### 2. Frontend (`frontend/`)
- Next.js 15 App Router using Server Components for data fetching and React 19 client components for rich interactivity.
- Built-in API client and rewrites that proxy `/api/*` and `/uploads/*` directly to the backend.
- Custom dynamic theme generator (`npm run generate:themes`).

---

## 🚀 Running the Project Locally

### Prerequisites
- **Node.js** v18 or higher (v20+ recommended)
- **npm** v9 or higher
- **PostgreSQL** instance (local or Supabase)

### Backend Quick Commands
```bash
cd backend
npm install
cp .env.example .env
# Edit .env with your DATABASE_URL and JWT_SECRET
npx prisma generate
npx prisma db push
npm run dev
```
> API runs at: `http://localhost:3001`

### Frontend Quick Commands
```bash
cd frontend
npm install
cp .env.example .env.local
npm run dev
```
> Web client runs at: `http://localhost:3000`

---

## 🔗 Useful Links

- **Main Repository:** [Metis-IITGandhinagar/meta-iitgn](https://github.com/Metis-IITGandhinagar/meta-iitgn)
- **Live Production:** [https://meta-iitgn-vercel.vercel.app](https://meta-iitgn-vercel.vercel.app)
- **Contribution Guide in Repo:** [`CONTRIBUTING.md`](https://github.com/Metis-IITGandhinagar/meta-iitgn/blob/main/CONTRIBUTING.md)