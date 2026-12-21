# Onus

**Know who did what on your team project.**

Onus is a collaborative project tracker for student and small-team projects. Teams share a single workspace for tasks, deadlines and resources, and every completed task earns effort points. That gives an objective, visual record of each member's contribution, so nobody has to argue about who carried the group.

![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Express](https://img.shields.io/badge/Express_5-000000?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase_Auth-FFCA28?logo=firebase&logoColor=black)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white)
![AWS Amplify](https://img.shields.io/badge/AWS_Amplify-FF9900?logo=awsamplify&logoColor=white)

---

## Features

**Teams**
- Create a team and share its generated join code, or join an existing team with a code
- Leave a team; tasks, members and resources are scoped to the user's current team

**Tasks**
- Create, edit and delete tasks with a description, due date, status and assignee chosen from a team-member dropdown
- Give each task an **effort** weight that counts toward contribution points
- Completion timestamps feed progress tracking over time

**Dashboards**
- **Team dashboard:** overall project completion, upcoming deadlines, progress over time, and a contribution chart showing each member's share of effort points
- **Individual dashboard:** your own points against the rest of the team, plus a personal activity timeline
- Expandable cards for a detailed view of any widget

**Calendar**: every task's due date in a month view.

**Project resources**: a shared library of links and uploaded files (PDFs, docs and so on), stored on Cloudinary.

**Authentication**
- Google sign-in, or email/password sign-in with required email verification
- The backend verifies every API request's Firebase ID token

**Responsive layout** that works on phones as well as desktop.

---

## Architecture

```
┌──────────────────────┐   Firebase ID token   ┌──────────────────────┐
│  React + Vite SPA    │ ────────────────────▶ │  Express REST API    │
│  (AWS Amplify)       │ ◀──────────────────── │  firebase-admin auth │
└─────────┬────────────┘        JSON           └─────────┬────────────┘
          │                                              │
          │ sign-in                                      │ pg
          ▼                                              ▼
   Firebase Auth                                   PostgreSQL
          │
          │ direct file upload
          ▼
     Cloudinary
```

- **Frontend:** React 19, React Router 7, Recharts for charts, Firebase Web SDK for auth
- **Backend:** Node.js and Express 5 with `pg`. An auth middleware verifies the Firebase token and upserts the user on each request.
- **Database:** PostgreSQL (local or AWS RDS)
- **Files:** uploaded straight from the browser to Cloudinary; the API stores only the resulting URL
- **Testing:** Playwright end-to-end tests for creating and editing tasks
- **Deployment:** frontend on AWS Amplify (`amplify.yml`)

### API overview

| Resource | Endpoints |
|---|---|
| `/api/tasks` | `GET /`, `GET /:id`, `POST /`, `PUT /:id`, `DELETE /:id` |
| `/api/teams` | `GET /me`, `GET /members`, `POST /create`, `POST /join`, `POST /leave` |
| `/api/deadlines` | `GET /`, `POST /`, `DELETE /:id` |
| `/api/resources` | `GET /`, `POST /link`, `POST /upload`, `DELETE /:id` |

---

## Project structure

```
onus/
├── src/
│   ├── api/            # fetch wrappers for each backend resource
│   ├── components/     # dashboard widgets, modals, sidebar
│   ├── pages/          # Login, Team setup, Tasks, Calendar
│   ├── App.jsx         # routing and dashboards
│   └── firebase.js     # Firebase client config
├── backend/
│   ├── routes/         # tasks, teams, deadlines, resources
│   ├── middleware/     # Firebase token verification
│   ├── db.js           # Postgres connection pool
│   └── server.js
├── tests/              # Playwright E2E specs
└── amplify.yml         # AWS Amplify build config
```

---

## Running locally

**Prerequisites:** Node.js 20+, PostgreSQL 14+, and a Firebase project with Google and Email/Password sign-in enabled.

### 1. Database

Create a database called `onus_db`, then create the tables:

<details>
<summary>Schema</summary>

```sql
CREATE TABLE teams (
  id SERIAL PRIMARY KEY,
  code VARCHAR(20) UNIQUE NOT NULL,
  name VARCHAR(255),
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  firebase_uid VARCHAR(128) UNIQUE NOT NULL,
  email VARCHAR(255),
  display_name VARCHAR(255),
  team_id INTEGER REFERENCES teams(id),
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE tasks (
  id SERIAL PRIMARY KEY,
  team_id INTEGER REFERENCES teams(id),
  title VARCHAR(255) NOT NULL,
  description TEXT,
  status VARCHAR(50) DEFAULT 'not_started',
  completed BOOLEAN NOT NULL DEFAULT FALSE,
  completed_at TIMESTAMP,
  due_date DATE,
  assignee VARCHAR(255),
  effort INTEGER DEFAULT 3,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE deadlines (
  id SERIAL PRIMARY KEY,
  team_id INTEGER REFERENCES teams(id),
  title VARCHAR(255) NOT NULL,
  date DATE NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE resources (
  id SERIAL PRIMARY KEY,
  team_id INTEGER REFERENCES teams(id),
  title VARCHAR(255) NOT NULL,
  url TEXT NOT NULL,
  type VARCHAR(20) NOT NULL,   -- 'link' or 'file'
  created_at TIMESTAMP DEFAULT NOW()
);
```
</details>

### 2. Backend

Create `backend/.env`:

```
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=your_password
DB_NAME=onus_db
DB_SSL=false          # "true" for hosted databases such as AWS RDS
```

Download a Firebase service account key (Firebase Console → Project settings → Service accounts) and save it as `backend/serviceAccountKey.json`. The file is git-ignored.

```bash
cd backend
npm install
npm install firebase-admin
npm start             # http://localhost:5001
```

### 3. Frontend

Create `.env` in the repo root:

```
VITE_API_URL=http://localhost:5001
```

```bash
npm install
npm run dev           # http://localhost:5173
```

To use your own Firebase project, update the config in `src/firebase.js`.

---

## Team

Built by [Jitisha Arora](https://github.com/jitisha-a) and [Nimsam067](https://github.com/Nimsam067).
