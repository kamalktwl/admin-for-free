# Admin for Free

A modern, responsive Next.js dashboard with authentication and public marketing pages, built as an admin panel experience.

## 🚀 What this app does

`Admin for Free` is a full-stack-style admin portal UI with:
- **Auth pages** (login/register + social auth buttons)
- **Backend dashboard** with metrics cards and spending views
- **Frontend site pages** (Home, About, Contact, Pricing)
- **Theme controls**, mobile sidebar, and reusable UI components

It is built on Next.js App Router and a design system of reusable UI components under `components/ui`.

## 📁 Key folders

- `app/` – Next.js App Router pages and nested layouts
  - `(auth)/` – login and register pages
  - `(backend)/` – admin dashboard and sidebar UI
  - `(frontend)/` – public marketing site pages
- `components/` – reusable components and icons
- `lib/` – utilities, preferences, and theme helpers
- `hooks/` – custom React hooks
- `public/` – static assets

## 🧭 Project pages

### Public (frontend)
- `/` – main landing page
- `/about` – about page
- `/contact` – contact page
- `/pricing` – pricing page

### Auth
- `/login` – login form
- `/register` – register form

### Backend
- `/dashboard` – admin dashboard with KPIs and analytics cards

## 🛠️ Run locally

1. Install dependencies

```bash
npm install
```

2. Start dev server

```bash
npm run dev
```

3. Open `http://localhost:3000`

## ✅ Main technologies

- Next.js (App Router)
- React
- Typescript
- Tailwind CSS (via classes in components)
- Custom reusable UI primitives in `components/ui`

## 🧩 How app is structured

- **Layouts**: `app/layout.tsx`, nested layouts in each route group
- **Pages**: `app/page.tsx` for homepage; `app/(backend)/dashboard/page.tsx` for dashboard
- **UI system**: `components/ui/*` has reusable controls (button, card, input, table, dialog, etc.)
- **Preferences + theme**: `lib/preferences/*` manages user theme and local-storage preferences

## 💡 Extend this app

- Add real API routes under `app/api/*` for auth, data, and dashboard endpoints
- Replace mock dashboard data with real queries
- Add proper auth sessions using NextAuth or custom JWT
- Add i18n, analytics, and admin user roles

## 📌 Notes for contributors

If you want to adapt this for your project:
1. Update branding and text in `app/(frontend)` and `app/(backend)` pages.
2. Add API handlers in `app/api` and connect with your database.
3. Keep UI components reusable by adding to `components/ui`.

---

### License

This repository is ready to use. Share it, modify it, and ship your admin dashboard quickly.
