# CECRP — Campus Event Compliance & Registration Portal v2.0

> A full-stack institutional web application built with **Node.js**, **Express.js**, **MySQL**, and vanilla JavaScript.  
> **Resume-ready:** Real database, JWT authentication, file uploads, compliance algorithms, and stored procedures.

---

## 🏗️ Architecture Overview

```
cecrp/
├── frontend/
│   └── index.html              ← Full frontend (single-file app, real API calls)
├── backend/
│   ├── server.js               ← Express server with security middleware
│   ├── db.js                   ← MySQL2 connection pool
│   ├── .env.example            ← Environment config template
│   ├── middleware/
│   │   └── auth.js             ← JWT authentication + role guard
│   └── routes/
│       ├── auth.js             ← Login, JWT, bcrypt password hashing
│       ├── events.js           ← Events CRUD + deadline classification
│       ├── registrations.js    ← Student registration + compliance score
│       ├── certificates.js     ← Real file upload (Multer + SHA-256)
│       ├── management.js       ← Escalation engine, audit actions
│       └── analytics.js        ← Dashboard data from MySQL views
└── database/
    └── cecrp_schema.sql        ← Complete MySQL schema (import in Workbench)
```

---

## ⚙️ Setup Instructions

### Prerequisites
- Node.js v18+
- MySQL 8.0+ (MySQL Workbench)
- A terminal

### Step 1: Database Setup (MySQL Workbench)
1. Open MySQL Workbench
2. Connect to your local MySQL server
3. Go to **File → Open SQL Script** → select `database/cecrp_schema.sql`
4. Click ⚡ (Execute All) — this creates the database, all tables, views, stored procedures, triggers, and seed data

### Step 2: Backend Setup
```bash
cd backend

# Install dependencies
npm install

# Create environment file
cp .env.example .env

# Edit .env — set your MySQL password:
# DB_PASSWORD=your_mysql_root_password
```

### Step 3: Start the Backend
```bash
npm start
# OR for development with auto-reload:
npm run dev
```
You should see:
```
✅ CECRP Backend running on http://localhost:3001
✅ MySQL connected successfully
```

### Step 4: Open the Frontend
Open `frontend/index.html` in a browser.
> 💡 Use VS Code Live Server or `npx serve frontend` for best results.

### Login Credentials
| Role       | User ID      | Password      |
|------------|--------------|---------------|
| Management | ADM01        | Password@123  |
| Student    | STU-CSE-4    | Password@123  |
| Student    | STU-ECE-2    | Password@123  |
| Student    | STU-MECH-3   | Password@123  |

---

## 🧠 Real Algorithms & Mechanisms

### 1. Compliance Score Algorithm
Each student registration is scored 0–100:
```
score = 100
  - 40 if no certificate uploaded
  - 10 per reminder received (capped at -30)
  - 20 if status is SUMMON_PENDING
  - 50 if status is DETAINED
  = min(0, result)
```
Used in: `registrations.js`, `management.js`, `v_compliance_summary` MySQL view

### 2. Smart Escalation Engine
Reminder escalation ladder in `management.js → handleEscalation()`:
```
reminder 1 → ACTIVE (gentle nudge)
reminder 2 → ACTIVE (warning)
reminder 3 → SUMMON_PENDING (auto-escalate)
manual      → DETAINED (upload blocked)
```
Also available as MySQL stored procedure: `CALL sp_run_escalation();`

### 3. Deadline Classification Algorithm
In `events.js → classifyEvent()`:
```
today > deadline       → CLOSED
0–3 days left          → CLOSING_SOON (urgency: 3)
4–7 days left          → ACTIVE       (urgency: 2)
> 7 days left          → UPCOMING     (urgency: 1)
```

### 4. SHA-256 Duplicate Certificate Detection
In `certificates.js`:
- Every uploaded file is hashed with SHA-256
- Hash is checked against all other students' uploads
- Duplicate files from different students are rejected

### 5. MySQL Database Views
Pre-computed views for fast analytics:
- `v_compliance_summary` — Per-student compliance score + stats
- `v_event_stats` — Event registrations, capacity, compliance %
- `v_dept_compliance` — Department-level aggregate stats

### 6. MySQL Trigger
`trg_after_cert_upload` — Automatically resets `reminder_count = 0` and `status = ACTIVE` when a certificate is uploaded.

---

## 🔐 Security Features

| Feature | Implementation |
|---|---|
| Password hashing | bcrypt (cost factor 10) |
| Authentication | JWT (8-hour expiry) |
| Rate limiting | 20 login attempts / 15min; 100 API calls/min |
| Security headers | Helmet.js |
| File validation | MIME type check + 5MB size limit |
| Role-based access | Middleware guard (student / management) |
| Duplicate detection | SHA-256 file hash comparison |
| SQL injection | Parameterized queries via mysql2 |
| Audit trail | Immutable `audit_log` table |

---

## 📡 REST API Endpoints

### Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/login | Login → returns JWT |
| GET | /api/auth/me | Get current user profile |
| POST | /api/auth/change-password | Change password (bcrypt) |

### Events
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/events | All events (classified) |
| GET | /api/events/:id | Single event |
| POST | /api/events | Create event (mgmt) |
| PUT | /api/events/:id | Update event (mgmt) |
| DELETE | /api/events/:id | Soft-delete event (mgmt) |

### Registrations
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/registrations/my | Student's registrations |
| POST | /api/registrations | Register for event |
| GET | /api/registrations/:id | Single registration |

### Certificates
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/certificates/upload/:reg_id | Upload certificate |
| GET | /api/certificates/:reg_id | Get cert info |

### Management (protected)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/management/registrations | All registrations (filterable) |
| POST | /api/management/remind/:id | Send reminder (escalation) |
| POST | /api/management/summon/:id | Issue summon |
| POST | /api/management/resolve/:id | Resolve case |
| POST | /api/management/detain/:id | Detain student |
| POST | /api/management/run-escalation | Trigger SP batch escalation |
| GET | /api/management/audit-log | Full audit trail |

### Analytics (protected)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/analytics/dashboard | KPI summary |
| GET | /api/analytics/compliance | Per-student scores |
| GET | /api/analytics/departments | Dept breakdown |
| GET | /api/analytics/events | Event stats |

---

## 💼 Resume Talking Points

**"CECRP — Full-Stack Institutional Compliance Portal"**

- Built a full-stack web application using **Node.js, Express.js, MySQL** and vanilla JavaScript
- Designed a normalized **relational MySQL database** with 8 tables, 3 analytical views, 1 stored procedure, and database triggers
- Implemented **JWT-based authentication** with bcrypt password hashing and role-based access control
- Developed a **Compliance Score Algorithm** (weighted 0–100 scoring per student) and a **Smart Escalation Engine** (auto-escalates non-compliant students through ACTIVE → SUMMON_PENDING → DETAINED states)
- Built real file upload functionality using **Multer** with SHA-256 hash-based duplicate detection across the entire student corpus
- Applied **rate limiting, security headers (Helmet.js), parameterized queries**, and a comprehensive audit log for all system actions
- Created an **Admin Audit Panel** with live filtering, compliance analytics, and bulk escalation via a MySQL Stored Procedure

**Tech Stack:** Node.js · Express.js · MySQL 8 · JWT · bcrypt · Multer · HTML/CSS/JS
