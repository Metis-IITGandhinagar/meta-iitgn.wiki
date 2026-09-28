# Backend Setup Guide ⚙️

This guide walks you through setting up and running the **Express 5 + Prisma ORM** backend API locally.

---

## 📋 Prerequisites

- **Node.js**: v18 or higher (v20+ LTS recommended)
- **npm**: v9 or higher
- **PostgreSQL**: A local PostgreSQL database (v14+) or a free cloud database like [Supabase](https://supabase.com).

---

## 🚀 Step-by-Step Local Setup

### 1. Install Dependencies
Navigate to the `backend/` folder and install packages:
```bash
cd backend
npm install
```

### 2. Configure Environment Variables
Create your local `.env` file by copying the template:
```bash
cp .env.example .env
```

Open `backend/.env` in your editor and configure the variables:

```env
# Server Port
PORT=3001
NODE_ENV=development

# Database Connection (PostgreSQL or Supabase)
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/wiki?schema=public"

# Supabase DDL Connection (Only if using Supabase Connection Pooler):
# DATABASE_URL_DDL="postgresql://postgres.[PROJECT-REF]:[PASSWORD]@aws-0-[REGION].pooler.supabase.com:5432/postgres"

# Authentication
JWT_SECRET=your_secret_key_at_least_32_characters_long

# CORS Allowed Origin
FRONTEND_URL=http://localhost:3000
```

> **Why two URLs if using Supabase?**  
> Supabase's port `6543` connection pooler runs in transaction mode (`?pgbouncer=true`) and rejects DDL statements (`CREATE TABLE`, `ALTER TABLE`). Direct migrations require port `5432` (`DATABASE_URL_DDL`).

### 3. Synchronize Database Schema
Generate the Prisma client bindings and push schema tables to your database:
```bash
# Generate Prisma Client
npx prisma generate

# Apply schema to database
npx prisma db push
```
*(If using Supabase pooler, run: `DATABASE_URL=$DATABASE_URL_DDL npx prisma db push`)*

### 4. Start the Development Server
```bash
npm run dev
```
The backend API server will start in live reload mode on **`http://localhost:3001`**.

---

## 📜 Available Scripts

| Script | Command | Purpose |
|---|---|---|
| `npm run dev` | `tsx watch src/server.ts` | Runs server with hot-reload via `tsx` |
| `npm run build` | `tsc` | Compiles TypeScript source to JavaScript (`dist/`) |
| `npm run start` | `node dist/server.js` | Runs compiled production code |
| `npx prisma studio` | `npx prisma studio` | Opens local web GUI to inspect database records |

---

## ☁️ Deployment (Render / VPS)

### Render Web Service Settings
- **Root Directory**: `backend`
- **Runtime**: `Node`
- **Build Command**:
  ```bash
  npm install && npx prisma generate && npm run build
  ```
- **Start Command**:
  ```bash
  npm start
  ```
- **Environment Variables**:
  - `DATABASE_URL`: Your production database URL.
  - `NODE_ENV`: `production`
  - `PORT`: (Set automatically by Render or default to 3001)
  - `JWT_SECRET`: Secure production secret.
  - `FRONTEND_URL`: Production URL of your Next.js frontend.