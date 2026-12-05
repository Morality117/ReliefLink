# ReliefLink

> Built for the **Nexconn Build Challenge 2026**

ReliefLink is a full-stack humanitarian emergency-response platform designed to streamline assistance requests, volunteer coordination, and real-time communication. The backend uses Node.js, Express.js, Supabase (PostgreSQL with Row Level Security), and the Nexconn Server SDK to provide RESTful APIs, JWT authentication, role-based access control (RBAC), and authorized real-time chat.

## Roles & Features

- **Residents:** Sign up, submit help requests (category, description, map pin), track request status, cancel pending requests, and chat with assigned volunteers.
- **Volunteers:** View open requests in a list and on a map, accept requests, update status (`In Progress`, `Resolved`), and chat with residents.
- **Administrators:** View all requests, verify submissions, assign volunteers, and add volunteer accounts.
- **Real-Time Chat:** Nexconn ChatUI with location sharing ("Send my location") and incoming message notifications across dashboards.

## Tech Stack

- **Frontend:** HTML, CSS, JavaScript, Vite, Nexconn ChatUI for Web, Google Maps
- **Backend:** Node.js, Express, Supabase (Auth, PostgreSQL, RLS), Nexconn Server SDK

## Folder Layout

```text
Homepage/          # Landing page
LoginSignupPage/   # Login and sign-up
Dashboards/        # Resident, volunteer, and admin views, request form, chat
js/api.js          # Shared client API layer (supports mock mode via USE_MOCK)
backend/           # Express server
```

## Getting Started

Prerequisites: **Node.js 18.12+** and **Git**.

### Option 1: Mock Mode (No Backend Required)

1. Install dependencies from the project root:
   ```bash
   npm install
   ```
2. Ensure `USE_MOCK = true` in `js/api.js`.
3. Start the dev server:
   ```bash
   npm run dev
   ```
4. Open `http://localhost:5173/Homepage/index.html` and sign in with a demo account:
   - **Resident:** `citizen@relieflink.test` / `citizen123`
   - **Volunteer:** `volunteer@relieflink.test` / `volunteer123`
   - **Admin:** `admin@relieflink.test` / `admin123`

### Option 2: Full Stack (With Backend)

1. Copy `backend/.env.example` to `backend/.env` and fill in your credentials (see below), and ensure your Supabase project/schema is configured.
2. Start the backend server:
   ```bash
   cd backend
   npm install
   node server.js
   ```
   *(Runs on `http://localhost:3000`)*
3. In a second terminal at the project root, set `USE_MOCK = false` in `js/api.js`, then start the frontend:
   ```bash
   npm install
   npm run dev
   ```
4. Open `http://localhost:5173` (use `localhost` rather than `127.0.0.1`).

### Environment Variables (`backend/.env`)

Create `backend/.env` from `backend/.env.example`. **Never commit `backend/.env` to version control.**

```env
SUPABASE_URL=
SUPABASE_PUBLISHABLE_KEY=
SUPABASE_SERVICE_ROLE_KEY=
NEXCONN_APP_KEY=
NEXCONN_APP_SECRET=
NEXCONN_PRIMARY_API_DOMAIN=
NEXCONN_SECONDARY_API_DOMAIN=
PORT=3000
FRONTEND_URL=
CORS_ORIGIN=
ALLOW_VERCEL_ORIGINS=false
ADMIN_CONTACT_EMAIL=
```

## Team

- **Debangan Chakraborty** – Lead Frontend, UI/UX, Nexconn ChatUI Integration & Deployment
- **Subhayu Chatterjee** – Backend API, Supabase Database/RLS & Nexconn Server SDK
- **Anwesan Mukkherjee** – Frontend Support
- **Sourati Ghosh** – UI & Workflow Testing
