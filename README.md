# LabEval Pro — Lab Automation & Evaluation System

**LabEval Pro** is a full-stack academic laboratory management, automated submission tracking, and evaluation platform built for universities and colleges. It streamlines the entire lab workflow across three role-based portals—**Student**, **Teacher**, and **Admin**—with real-time notifications, Supabase authentication & storage, and comprehensive audit logging.

---

## Table of Contents

1. [How the Project Works](#how-the-project-works)
2. [Role-Based User Guides](#role-based-user-guides)
   - [Student Portal](#1-student-portal)
   - [Teacher Portal](#2-teacher-portal)
   - [Admin Portal](#3-admin-portal)
3. [System Architecture](#system-architecture)
   - [High-Level Architecture Diagram](#high-level-architecture-diagram)
   - [Frontend Architecture](#frontend-architecture)
   - [Backend Architecture](#backend-architecture)
   - [Database Schema & Migrations](#database-schema--migrations)
   - [Authentication, Authorization & RLS](#authentication-authorization--rls)
   - [Real-Time Notifications & File Storage](#real-time-notifications--file-storage)
4. [API Reference](#api-reference)
5. [Project Structure](#project-structure)
6. [Setup & Local Development](#setup--local-development)

---

## How the Project Works

LabEval Pro digitizes the end-to-end lifecycle of college/university lab coursework:

1. **User Onboarding & Role Assignment**:
   - Users register or sign in via Supabase Auth (`/register`, `/login`).
   - A PostgreSQL trigger (`handle_new_user`) automatically creates a corresponding row in `public.profiles` with metadata (`full_name`, `role`, `enrollment_no`, `department`, `semester`, `session`, `section`, `email`).
   - On app load, the React frontend resolves the user's Supabase session and role from `profiles`, stores it in Zustand (`useAuthStore`), and routes them to `/student/dashboard`, `/teacher/dashboard`, or `/admin/dashboard`.

2. **Experiment Creation & Batch Assignment**:
   - **Teachers** create lab experiments with a title, subject, description, deadline, optional instructions URL, and target batch filters (`target_semester`, `target_session`, `target_section`).
   - Teachers assign experiments to matching students, creating records in `experiment_assignments` with an initial status of `pending`.

3. **Code Submission & Late-Submission Workflow**:
   - **Students** view their assigned experiments and upload source code files (up to 10 MB via Multer).
   - Files are stored in **Supabase Storage**, and metadata (`language`, `version`, `is_late`) is recorded in `code_submissions`.
   - If submitted past the experiment's `deadline`, `is_late` is flagged and students can provide a `late_reason`, which teachers/admins can review (`approve` or `reject`) via `POST /api/submissions/:id/review-late`.

4. **Lab Record Upload & Verification**:
   - **Students** upload written/formatted lab record sheets (PDF/Word, up to 20 MB) to `lab_records`.
   - **Teachers** verify records individually (`PATCH /api/lab-records/:recordId/verify`) or in bulk (`POST /api/lab-records/batch-verify`).

5. **Code Execution & Grading (Evaluations)**:
   - **Teachers/Admins** can trigger `POST /api/submissions/:id/execute` to run a simulated execution check returning `stdout`, `stderr`, `exitCode`, and `testCases`.
   - **Teachers** grade submissions (`marks` 0–10, `max_marks`, `remarks`, optional `is_draft`) in `evaluations`.

6. **Resubmissions & Marks Revisions**:
   - If a student needs another attempt, they submit a **Resubmission Request** (`resubmission_requests`) with a justification; **Teachers** approve or reject it.
   - Once an evaluation is finalized, if a teacher needs to change marks, they submit a **Marks Revision Request** (`marks_revision_requests`) with original marks, requested marks, and justification; **Admins** review and approve/reject it.

7. **Real-Time Notifications & Audit Trail**:
   - Key actions (grading, resubmission decisions, marks revisions, etc.) insert rows into `notifications` (broadcast over **Supabase Realtime**) and `audit_logs` for administrative traceability.

---

## Role-Based User Guides

### 1. Student Portal
Accessible at `/student/*` (protected for `role === 'student'`).

- **Dashboard (`/student/dashboard`)**: Overview of assigned experiments, submission statuses, recent evaluations, and pending tasks.
- **My Experiments (`/student/experiments`)**: View all assigned lab experiments, deadlines, instructions, and current assignment status (`pending`, `submitted`, `late`, `verified`).
- **Submit Code (`/student/submit`)**: Upload source code files (max 10 MB) for an assigned experiment. Automatically tracks version numbers and flags late submissions with an optional reason.
- **Lab Records (`/student/records`)**: Upload lab record documents (max 20 MB) and track verification status (`pending`, `submitted`, `verified`).
- **Resubmissions (`/student/resubmissions`)**: Submit resubmission requests with justification for reviewed/locked experiments and track teacher approval status (`pending`, `approved`, `rejected`).
- **My Progress (`/student/progress`)**: View personal completion rates, marks breakdown, and performance analytics.
- **Notification Bell (Header)**: Real-time dropdown showing alerts when submissions are graded, resubmissions are reviewed, or deadlines/updates occur. *(Note: the dedicated `/student/notifications` page currently uses `PlaceholderView` while the header `NotificationBell` handles live notifications.)*

---

### 2. Teacher Portal
Accessible at `/teacher/*` (protected for `role === 'teacher'`).

- **Dashboard (`/teacher/dashboard`)**: Summary of created experiments, pending submissions to grade, unverified lab records, and batch progress metrics.
- **Experiments (`/teacher/experiments`)**: Create, edit, archive, delete, and assign experiments to students filtered by semester, session, and section.
- **Submissions (`/teacher/submissions`)**:
  - Inspect student code submissions across versions.
  - Run simulated code execution (`execute`) to view `stdout`, `stderr`, `exitCode`, and `testCases`.
  - Review late submissions (`approve`/`reject` with comments).
  - Create or update evaluations (marks 0–10, remarks, draft/finalized state).
- **Lab Verification (`/teacher/verification`)**: Review uploaded student lab records and verify them individually or in batches.
- **Resubmissions (`/teacher/resubmissions`)**: Review student resubmission requests and approve/reject them with a teacher note.
- **Evaluations & Marks Revision (`/teacher/evaluations`, `/teacher/revisions`)**: Backend APIs for listing evaluations and requesting marks revisions (`POST /api/marks-revisions`) are active; these two sidebar routes currently render `PlaceholderView` in the UI.

---

### 3. Admin Portal
Accessible at `/admin/*` (protected for `role === 'admin'`).

- **Dashboard (`/admin/dashboard`)**: System-wide statistics (`GET /api/admin/stats`) covering users, experiments, submissions, and platform activity.
- **User Management (`/admin/users`)**: View all registered users, filter/manage accounts, update user roles (`student`, `teacher`, `admin`), or remove user accounts.
- **Marks Revision (`/admin/revisions`)**: Review teacher-submitted marks revision requests (`marks_revision_requests`), inspect original vs. requested marks and justification, and approve or reject with an admin note.
- **All Submissions, Audit Logs & Reports (`/admin/submissions`, `/admin/audit-logs`, `/admin/reports`)**: Backend endpoints for system-wide submissions and filtered/paginated audit logs (`GET /api/admin/audit-logs`) are implemented; these three sidebar routes currently render `PlaceholderView` in the UI.

---

## System Architecture

### High-Level Architecture Diagram

```mermaid
flowchart LR
    subgraph Client["Frontend (React 19 + Vite + TypeScript)"]
        UI["Role Portals\n(Student / Teacher / Admin)"]
        Store["Zustand Auth Store"]
        API["Fetch API Client\n(Bearer JWT)"]
        RT["Supabase Realtime\n(NotificationBell)"]
    end

    subgraph Server["Backend (Node.js + Express 5)"]
        MW["Middleware\n(Helmet, CORS, Auth, Role, Zod, Multer)"]
        CTRL["Controllers & Services\n(Audit, Notifications, Storage)"]
    end

    subgraph Supa["Supabase Platform"]
        Auth["Supabase Auth\n(GoTrue JWT)"]
        DB["PostgreSQL + RLS"]
        StoreBuckets["Supabase Storage\n(Code & Lab Records)"]
        Pub["Realtime Publication\n(notifications)"]
    end

    UI --> Store
    UI --> API
    RT <--> Pub
    API -->|HTTPS + Bearer Token| MW
    MW --> CTRL
    CTRL -->|supabaseAdmin (Service Role)| DB
    CTRL -->|Upload/Delete Files| StoreBuckets
    MW -->|Verify JWT| Auth
    UI -->|Sign In / Session| Auth
```

---

### Frontend Architecture

Located in `FrontEnd/`:

- **Stack**: React 19, TypeScript, Vite 8, Tailwind CSS v4, React Router v7, Zustand, Recharts, PrismJS, Lucide React, `react-hot-toast`.
- **Routing & Access Control** (`FrontEnd/src/App.tsx`, `src/components/ProtectedRoute.tsx`):
  - Public routes: `/`, `/login`, `/register`.
  - Role-guarded routes via `<ProtectedRoute roles={[...]} />` wrapping dedicated layouts:
    - `StudentLayout` (`/student/*`)
    - `TeacherLayout` (`/teacher/*`)
    - `AdminLayout` (`/admin/*`)
- **State Management** (`src/store/authStore.ts`):
  - Zustand store holding `user`, `role`, `session`, and `loading`, synchronized with `supabase.auth.getSession()` and `supabase.auth.onAuthStateChange()`.
- **API Communication** (`src/lib/api.ts`):
  - Wraps `fetch` with `apiGet`, `apiPost`, `apiPut`, `apiPatch`, `apiDelete`, and `apiPostFormData`.
  - Automatically attaches the Supabase `access_token` as `Authorization: Bearer <token>` and redirects to `/login` on `401 Unauthorized`.

---

### Backend Architecture

Located in `BackEnd/`:

- **Stack**: Node.js (ES Modules), Express 5, `@supabase/supabase-js`, Zod, Multer, Helmet, CORS, Morgan.
- **Entry Point**: `BackEnd/server.js` loads `dotenv` and starts `BackEnd/app.js`.
- **Middleware Pipeline**:
  1. **Security & Parsing**: `helmet()`, `cors({ origin: CLIENT_URL, credentials: true })`, `morgan('dev')`, `express.json()`, `express.urlencoded()`.
  2. **Authentication** (`src/middleware/auth.js`): Extracts the Bearer JWT, validates it with `supabaseAdmin.auth.getUser(token)`, and loads the user's `profiles` row into `req.user`.
  3. **Role Authorization** (`src/middleware/role.js`): `allowRoles(...roles)` restricts routes to specific roles (`student`, `teacher`, `admin`).
  4. **File Uploads**: `multer` with `memoryStorage()` (10 MB for code submissions, 20 MB for lab records).
  5. **Validation** (`src/middleware/validate.js`): Validates request payloads using **Zod** schemas (`src/schemas/*.schema.js`).
  6. **Error Handling** (`src/middleware/errorHandler.js`): Centralized Express error handler.
- **Services** (`src/services/`):
  - `audit.js`: Writes structured entries (`actor_id`, `action`, `target_table`, `target_id`, `metadata`) to `audit_logs`.
  - `notification.js`: Inserts user alerts into `notifications`.
  - `supabaseStorage.js`: Uploads/deletes files in Supabase Storage buckets (auto-creating public buckets if missing) and returns public URLs.

---

### Database Schema & Migrations

Managed via SQL migrations in `BackEnd/supabase/migrations/` (`00001` through `00013`):

| Table | Purpose | Key Columns |
| :--- | :--- | :--- |
| `profiles` | User profile & role metadata (synced from `auth.users` via trigger) | `id`, `full_name`, `role`, `enrollment_no`, `department`, `semester`, `session`, `section`, `email`, `is_active`, `last_notification_viewed_at` |
| `experiments` | Lab experiments created by teachers | `id`, `title`, `subject`, `description`, `instructions_url`, `created_by`, `deadline`, `is_archived`, `target_semester`, `target_session`, `target_section` |
| `experiment_assignments` | Links experiments to assigned students | `id`, `experiment_id`, `student_id`, `status` (`pending`, `submitted`, `late`, `verified`) |
| `code_submissions` | Student code uploads & late review metadata | `id`, `experiment_id`, `student_id`, `file_url`, `language`, `version`, `is_late`, `late_reason`, `late_status`, `late_reviewed_by`, `late_teacher_comment` |
| `lab_records` | Uploaded lab record documents | `id`, `student_id`, `experiment_id`, `file_url`, `status` (`submitted`, `pending`, `verified`) |
| `evaluations` | Teacher marks & feedback on submissions | `id`, `submission_id`, `teacher_id`, `marks`, `max_marks`, `remarks`, `is_draft`, `evaluated_at` |
| `resubmission_requests` | Student requests to resubmit locked/late work | `id`, `student_id`, `experiment_id`, `justification`, `status` (`pending`, `approved`, `rejected`), `teacher_note` |
| `marks_revision_requests` | Teacher requests for admin-approved mark changes | `id`, `evaluation_id`, `teacher_id`, `original_marks`, `requested_marks`, `justification`, `status`, `admin_note` |
| `notifications` | User alerts (Realtime-enabled) | `id`, `user_id`, `message`, `is_read`, `created_at` |
| `audit_logs` | Immutable action trail for accountability | `id`, `actor_id`, `action`, `target_table`, `target_id`, `metadata`, `created_at` |

---

### Authentication, Authorization & RLS

- **Two-Layer Security**:
  1. **Express API Layer**: Verifies Supabase JWTs and enforces role checks (`allowRoles`) plus ownership checks inside controllers.
  2. **PostgreSQL Row Level Security (RLS)**: Enabled on all tables (`00003_rls_policies.sql`, `00005_fix_rls_recursion.sql`, `00010_experiment_assignments_rls.sql`), ensuring direct client queries via `@supabase/supabase-js` can only access authorized rows.
  - The backend uses `SUPABASE_SERVICE_ROLE_KEY` (`supabaseAdmin`) for privileged server-side operations.

---

### Real-Time Notifications & File Storage

- **Real-Time Notifications**: `notifications` is added to `supabase_realtime` (`00013_add_last_notification_viewed_at_to_profiles.sql`). `NotificationBell.tsx` subscribes to `postgres_changes` filtered by `user_id=eq.${user.id}`, updating the unread badge and list instantly without polling.
- **File Storage**: Code submissions and lab record documents are uploaded in memory via Multer and stored in Supabase Storage buckets via `supabaseStorage.js`.

---

## API Reference

All routes (except `/health`, `/api/register`, `/api/login`) require `Authorization: Bearer <supabase_jwt>`.

| Prefix | Endpoints | Allowed Roles |
| :--- | :--- | :--- |
| **Health** | `GET /health` | Public |
| **Auth & Profile** | `POST /api/register`, `POST /api/login`<br>`GET /api/auth/me`, `PUT /api/auth/profile`<br>`GET /api/admin/users`, `PUT /api/admin/users/:userId/role` | Public<br>Authenticated<br>Admin |
| **Experiments** | `POST /api/experiments`, `PUT /api/experiments/:id`, `POST /api/experiments/:id/assign`<br>`GET /api/experiments`, `GET /api/experiments/:id`<br>`PATCH /api/experiments/:id/archive`, `DELETE /api/experiments/:id` | Teacher<br>All (role-filtered)<br>Teacher / Admin |
| **Submissions** | `POST /api/submissions`<br>`GET /api/submissions`, `GET /api/submissions/:id`<br>`POST /api/submissions/:id/execute`, `POST /api/submissions/:id/review-late` | Student<br>All (role-filtered)<br>Teacher / Admin |
| **Lab Records** | `POST /api/lab-records`<br>`GET /api/lab-records`<br>`PATCH /api/lab-records/:recordId/verify`, `POST /api/lab-records/batch-verify` | Student<br>All (role-filtered)<br>Teacher |
| **Evaluations** | `POST /api/evaluations`, `PUT /api/evaluations/:id`<br>`GET /api/evaluations`, `GET /api/evaluations/:id` | Teacher<br>All (role-filtered) |
| **Resubmissions** | `GET /api/resubmissions`<br>`POST /api/resubmissions`, `POST /api/resubmissions/request`<br>`PUT /api/resubmissions/:id/review` | All (role-filtered)<br>Student<br>Teacher |
| **Marks Revisions** | `GET /api/marks-revisions`<br>`POST /api/marks-revisions`, `POST /api/marks-revisions/request`<br>`PUT /api/marks-revisions/:id/review` | Teacher / Admin<br>Teacher<br>Admin |
| **Progress** | `GET /api/progress/me`<br>`GET /api/progress/batch`, `GET /api/progress/:studentId`<br>`GET /api/progress` | Student<br>Teacher / Admin<br>All |
| **Notifications** | `GET /api/notifications`, `PATCH /api/notifications/viewed`, `PATCH /api/notifications/read`, `PATCH /api/notifications/:id/read` | Authenticated |
| **Admin** | `GET /api/admin/users`, `DELETE /api/admin/users/:id`, `GET /api/admin/stats`, `GET /api/admin/audit-logs` | Admin |

---

## Project Structure

```text
LabAutomationSystem/
├── BackEnd/
│   ├── app.js                     # Express app, middleware & route mounting
│   ├── server.js                  # HTTP server entry point
│   ├── .env.example               # Backend env template
│   ├── src/
│   │   ├── config/supabase.js     # supabaseAdmin client + WebSocket polyfill
│   │   ├── controllers/           # Business logic per domain
│   │   ├── middleware/            # auth, role, validate (Zod), errorHandler
│   │   ├── routes/                # Express route definitions
│   │   ├── schemas/               # Zod request validation schemas
│   │   └── services/              # audit, notification, supabaseStorage
│   └── supabase/
│       ├── config.toml            # Supabase local/CLI config
│       └── migrations/            # SQL schema, RLS policies & triggers (00001–00013)
└── FrontEnd/
    ├── README.md                  # Frontend-specific notes
    ├── .env.example               # Frontend env template
    ├── index.html
    ├── vite.config.ts
    └── src/
        ├── App.tsx                # Router & auth initialization
        ├── components/            # ProtectedRoute, NotificationBell, ErrorBoundary, etc.
        ├── layouts/               # DashboardLayout, StudentLayout, TeacherLayout, AdminLayout
        ├── lib/                   # api.ts, supabase.ts, dbUtils.ts
        ├── pages/
        │   ├── Landing.tsx        # Public landing page
        │   ├── auth/              # Login.tsx, Register.tsx
        │   ├── student/           # Dashboard, Experiments, SubmitCode, LabRecords, ResubmissionRequest, Progress
        │   ├── teacher/           # Dashboard, Experiments, Submissions, LabVerification, Resubmissions
        │   └── admin/             # Dashboard, UserManagement, MarksRevision
        └── store/                 # authStore.ts (Zustand)
```

---

## Setup & Local Development

### Prerequisites
- **Node.js** (v18+ recommended) & **npm**
- A **Supabase** project (with Auth, PostgreSQL, Storage, and Realtime enabled)

### 1. Database Setup (Supabase)
Apply the SQL migrations in `BackEnd/supabase/migrations/` in order (`00001` through `00013`) using the Supabase SQL Editor or Supabase CLI (`supabase db push`).

### 2. Backend Setup
```bash
cd BackEnd
npm install
cp .env.example .env
```

Configure `BackEnd/.env`:
```env
PORT=5001
SUPABASE_URL=your-supabase-project-url
SUPABASE_SERVICE_ROLE_KEY=your-supabase-service-role-key
CLIENT_URL=http://localhost:5173
```
> **Note**: `BackEnd/.env.example` defaults `PORT=5000`, while `FrontEnd/src/lib/api.ts` defaults `VITE_API_URL` to `http://localhost:5001`. Make sure `PORT` and `VITE_API_URL` match.

Start the backend server:
```bash
npm run dev   # uses nodemon
# or
npm start     # node server.js
```

### 3. Frontend Setup
```bash
cd FrontEnd
npm install
cp .env.example .env
```

Configure `FrontEnd/.env`:
```env
VITE_SUPABASE_URL=your-supabase-project-url
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
VITE_API_URL=http://localhost:5001
```

Start the frontend development server:
```bash
npm run dev
```

The application will be available at `http://localhost:5173`.

### Useful Frontend Scripts
- `npm run build` — Type-check (`tsc -b`) and build production bundle (`vite build`)
- `npm run lint` — Run ESLint across the frontend codebase
- `npm run preview` — Preview the production build locally

