# How to Contribute to Meta IITGN 🤝

Contributions from students and open-source contributors make this platform better for everyone. Follow this guide to submit code, fix bugs, or add features.

---

## 📋 The Main Contribution Steps

1. **Fork the Repository:** Click the "Fork" button at the top right of [Metis-IITGandhinagar/meta-iitgn](https://github.com/Metis-IITGandhinagar/meta-iitgn).
2. **Clone your fork locally:**
   ```bash
   git clone https://github.com/<your-username>/meta-iitgn.git
   cd meta-iitgn
   ```
3. **Create a new branch:** Always create a feature branch off `main` with a descriptive name.
   ```bash
   git checkout -b feat/user-bookmarks-filter
   ```
4. **Setup your environment:** Set up the backend (`cd backend && npm install`) and frontend (`cd frontend && npm install`) using their respective `.env.example` files.
5. **Make your changes:** Write clean, modular, and typed code following the project conventions.
6. **Verify and test:**
   - In `frontend/`: run `npm run lint`
   - In `backend/`: run `npm run build`
7. **Commit using Conventional Commits:**
   ```bash
   git commit -m "feat(frontend): add bookmarks filter by category"
   ```
8. **Push to your fork and open a Pull Request:** Submit a PR against `main` on the upstream repository.

---

## 🌿 Branch Naming Conventions

To keep our repository organized, use a lowercase **type prefix** followed by a short kebab-case description:

### Format
`<prefix>/<short-description>`

### Core Prefixes
- **`feat/`**: For adding new features or capabilities (e.g., `feat/google-oauth-login`).
- **`fix/`**: For bug fixes (e.g., `fix/cors-origin-issue`).
- **`chore/`**: For maintenance, dependencies, or tooling updates (e.g., `chore/bump-prisma-version`).
- **`docs/`**: For documentation improvements (e.g., `docs/update-wiki-setup`).
- **`refactor/`**: For code restructurings without behavioral changes (e.g., `refactor/auth-service`).
- **`perf/`**: For performance optimizations (e.g., `perf/image-loading-optimization`).

---

## 🏷️ Commit Message & PR Tagging (Release Please)

This repository uses **Google Release Please** to automate versioning and changelogs. All PR titles and commit messages must strictly adhere to the **Conventional Commits** specification:

```text
<type>(<optional-scope>): <short description>
```

### Supported Tags

| PR Tag | Changelog Heading | Release Type | Example |
|---|---|---|---|
| **`feat`** | Features | **Minor bump** | `feat(frontend): add dark mode toggle` |
| **`fix`** | Bug Fixes | **Patch bump** | `fix(backend): correct token expiration check` |
| **`chore`** | Miscellaneous | *No bump* | `chore: update dependencies` |
| **`docs`** | Documentation | *No bump* | `docs: add wiki setup guide` |
| **`style`** | Styles & Formatting | *No bump* | `style(frontend): format with prettier` |
| **`refactor`** | Code Refactoring | *No bump* | `refactor(backend): modularize auth middleware` |
| **`perf`** | Performance Improvements | **Patch bump** | `perf(frontend): lazy load tiptap editor` |
| **`test`** | Tests | *No bump* | `test: add user controller unit test` |
| **`other`** | Other Changes | *No bump* | `other: update repo config` |

### Scope Conventions
Specify the affected package in parentheses:
- `feat(frontend): ...`
- `fix(backend): ...`
- `docs: ...`

---

## 📐 Coding Guidelines

### Backend Architecture
- **Pure JSON**: Only JSON responses are returned. Never return HTML or UI redirects from API endpoints.
- **Statelessness**: No server sessions; authentication is strictly JWT-based.
- **Standard Envelopes**:
  - Success: `{ "success": true, "data": { ... } }`
  - Error: `{ "success": false, "error": { "code": "...", "message": "..." } }`
- **Route Versioning**: Prefix routes with `/api/v1/`.

### Frontend Architecture
- **Next.js App Router**: Use Server Components for data fetching and static markup; add `"use client"` only when hooks or DOM events are needed.
- **Centralized API**: Make API calls through `src/api` or `src/lib/api.ts`.
- **Accessibility & Mobile**: Ensure semantic HTML and fully responsive layouts across mobile and desktop.
- **Security**: Never use `dangerouslySetInnerHTML` on unvalidated or untrusted content.

---

## 🚀 Submitting a Pull Request (PR)

Before opening your PR:
- [ ] Code compiles without errors (`npm run build` in backend).
- [ ] Code passes linting (`npm run lint` in frontend).
- [ ] Commits are clean and descriptive.
- [ ] PR title follows `<type>(<scope>): <description>`.
- [ ] PR description outlines what changed, why, and includes screenshots for UI updates.
- [ ] Link related issues (e.g., `Fixes #123`).

Thank you for contributing to Meta IITGN!