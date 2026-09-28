# Frontend Setup Guide 🌐

This guide walks you through setting up and running the **Next.js 15 (App Router)** frontend application locally.

---

## 📋 Prerequisites

- **Node.js**: v18.0.0 or higher (v20+ LTS recommended). Check with `node -v`.
- **npm**: v9 or higher. Check with `npm -v`.
- A running instance of the backend API (see [Setup-Backend](Setup-Backend)).

---

## 🚀 Step-by-Step Local Setup

### 1. Install Dependencies
Navigate into the `frontend/` directory and install packages:
```bash
cd frontend
npm install
```

### 2. Configure Environment Variables
Create your local environment file from the template:
```bash
cp .env.example .env.local
```

Open `frontend/.env.local` and set:
```env
# Backend API base URL
NEXT_PUBLIC_API_URL=http://localhost:3001

# URL for Next.js internal proxy rewrites (/api/* -> backend)
BACKEND_INTERNAL_URL=http://localhost:3001

# Google OAuth 2.0 Web Client ID (Optional for local development)
NEXT_PUBLIC_GOOGLE_CLIENT_ID=your_google_client_id.apps.googleusercontent.com
```

### 3. Generate Theme Tokens
Before the application runs for the first time, theme tokens must be compiled:
```bash
npm run generate:themes
```
*(Note: `npm run dev` also automatically runs this script via `predev`).*

### 4. Start the Development Server
```bash
npm run dev
```

Open **`http://localhost:3000`** in your browser.

---

## 📜 Available Scripts

| Script | Command | Purpose |
|---|---|---|
| `dev` | `next dev --turbopack` | Starts Next.js development server with Turbopack |
| `build` | `next build` | Creates an optimized production build |
| `start` | `next start` | Runs the compiled production build |
| `lint` | `eslint` | Runs ESLint to check for code and type issues |
| `generate:themes` | `node scripts/generate-themes.mjs` | Generates CSS color themes |

---

## 🔧 Troubleshooting

### Ghost Errors or Cache Issues
If you experience caching or stale build errors, reset the Next.js cache and node_modules:
```bash
# Clear Next.js cache
rm -rf .next

# Reinstall dependencies if needed
rm -rf node_modules package-lock.json
npm install
```

### API Connection Issues
Ensure the backend is running on `http://localhost:3001` and verify that `NEXT_PUBLIC_API_URL` and `BACKEND_INTERNAL_URL` in `frontend/.env.local` are set to `http://localhost:3001`.
