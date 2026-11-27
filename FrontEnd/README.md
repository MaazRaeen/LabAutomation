# LabEval Pro — Frontend

This directory contains the **React + TypeScript + Vite** frontend for **LabEval Pro** (`LabAutomationSystem`).

> For the complete system documentation—including **how the project works**, **Student / Teacher / Admin user guides**, **full-stack architecture**, **database schema**, and **API reference**—see the root [README.md](../README.md).

---

## Tech Stack

- **Framework**: React 19 + TypeScript + Vite 8
- **Styling**: Tailwind CSS v4 (`@tailwindcss/vite`)
- **Routing**: `react-router-dom` v7 with role-guarded routes (`ProtectedRoute`)
- **State Management**: `zustand` (`src/store/authStore.ts`)
- **Backend & Auth Integration**: `@supabase/supabase-js` (Auth + Realtime notifications) + Fetch API client (`src/lib/api.ts`)
- **UI & Visualization**: `lucide-react`, `recharts`, `prismjs`, `react-hot-toast`

---

## Portal Structure

- **Public**:
  - `/` — Landing page (`src/pages/Landing.tsx`)
  - `/login`, `/register` — Authentication (`src/pages/auth/`)
- **Student Portal (`/student/*`)** (`src/layouts/StudentLayout.tsx`):
  - `dashboard`, `experiments`, `submit`, `records`, `resubmissions`, `progress`, `notifications`
- **Teacher Portal (`/teacher/*`)** (`src/layouts/TeacherLayout.tsx`):
  - `dashboard`, `experiments`, `submissions`, `verification`, `evaluations`, `resubmissions`, `revisions`
- **Admin Portal (`/admin/*`)** (`src/layouts/AdminLayout.tsx`):
  - `dashboard`, `users`, `submissions`, `revisions`, `audit-logs`, `reports`

---

## Environment Variables

Copy `.env.example` to `.env` in `FrontEnd/`:

```env
VITE_SUPABASE_URL=your-supabase-project-url
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
VITE_API_URL=http://localhost:5001
```

---

## Commands

```bash
npm install      # Install dependencies
npm run dev      # Start Vite dev server (http://localhost:5173)
npm run build    # Type-check (tsc -b) and build production bundle
npm run lint     # Run ESLint
npm run preview  # Preview production build
```
