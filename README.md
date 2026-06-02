# INEXA_AI Enhanced Examcell Management System

> End-to-end **Exam Cell Management** for Students, Faculty, Invigilation Slots, Timetables, and Seating Arrangements — with **AI-assisted auto-allocation** for invigilators.

## Overview
This repository contains a full-stack system:
- **Frontend (React)**: dashboards & management UI (Admin/Faculty/Student views)
- **Backend (Express + MongoDB)**: REST APIs, file uploads (Excel/Images), and the data models

### What you can do
- Manage **Students** (register/login, CRUD)
- Manage **Faculty** (upload faculty sheets, verify email, export)
- Manage **Slots / Invigilation** (manual assign + auto-assign)
- Upload & query **Timetables**
- Generate **Seating Arrangements** and fetch seating details for a specific student

---

## Tech Stack

### Frontend
- React 19
- react-router-dom
- Axios
- Bootstrap + TailwindCSS

### Backend
- Node.js + Express
- MongoDB + Mongoose
- multer (uploads)
- xlsx (Excel parsing/export)
- cors, dotenv

---

## Repo Structure
```
MIni_pro/
  backend/
    server.js
    models/
    routes/
    uploads/
  src/
    components/
    App.js
  public/
  package.json
  backend/package.json
  README.md
```

---

## Requirements
- Node.js (LTS recommended)
- MongoDB running locally or available via MongoDB Atlas

---

## Getting Started

### 1) Frontend
From the project root:

```bash
npm install
npm start
```

Frontend runs on:
- `http://localhost:3000`

### 2) Backend
```bash
cd backend
npm install
npm start
```

Backend runs on:
- `http://localhost:5000` (default)

---

## Environment Variables (Backend)
Backend uses `dotenv`.

Create:
- `backend/.env`

Example:
```env
MONGO_URI=mongodb://127.0.0.1:27017/examcell
PORT=5000
```

Defaults if not provided:
- `MONGO_URI`: `mongodb://127.0.0.1:27017/examcell`
- `PORT`: `5000`

---

## Backend API
Base routes are mounted under `/api`.

### Health Check
- **GET** `/api/health`

### Backend Landing Response
- **GET** `/`

Returns a JSON with a short message and main endpoint references.

---

## Students API
Base path: `/api/students`

- **POST** `/register`
- **POST** `/login`
- **GET** `/`
- **GET** `/:id`
- **PUT** `/:id`
- **DELETE** `/:id`

---

## Faculty API
Base path: `/api/faculty`

### Upload faculty sheet
- **POST** `/upload`

`multipart/form-data` fields:
- `file` (Excel/CSV)
- `semester`
- `mode` (optional)
  - `replace` (default)
  - `upsert`

### Faculty management
- **GET** `/`
- **POST** `/verify-email`
- **GET** `/stats`
- **GET** `/duty-summary`
- **GET** `/template`
- **DELETE** `/all`
- **DELETE** `/:id`
- **PATCH** `/:id/availability`

### Export
- **GET** `/export`
- **GET** `/export/data`

---

## Slots & Invigilation API
Base path: `/api/slots`

### Faculty helper endpoints
- **GET** `/faculty-list`
- **POST** `/faculty-verify`
- **GET** `/faculty-detail/:id`

### Slots CRUD
- **POST** `/`
- **GET** `/` (optional `?semester=N`)
- **GET** `/:id`
- **PUT** `/:id`
- **DELETE** `/:id`

### AI-assisted auto assignment
- **POST** `/auto-assign`

Body:
```json
{ "semester": "4" }
```

High-level behavior:
- Assigns only to slots still needing invigilators
- Avoids double booking for same date & time
- Applies Saturday constraint for professors (per code logic)
- Uses `dutyCount` load balancing (lowest dutyCount first)

### Confirm & adjustments (swap requests)
- **POST** `/:slotId/confirm/:facultyId`
- **POST** `/:slotId/adjust/:facultyId`
- **GET** `/adjustments/all`
- **GET** `/adjustments/:facultyId`
- **POST** `/adjustments/reset-corrupted`
- **POST** `/adjustments/:compositeId/approve`
- **POST** `/adjustments/:compositeId/reject`

### Export schedule
- **GET** `/export/schedule` (optional `?semester=N`)

---

## Timetable API
Base path: `/api/timetables`

- **POST** `/upload` (file upload; Excel/images/PDF/DOC support)
- **GET** `/` (optional `?semester=N` — accepts multiple semester formats)
- **GET** `/:id/view`
- **DELETE** `/:id`

---

## Seating Arrangement API
Base path: `/api/seating`

### Generate & list arrangements
- **POST** `/generate`
- **GET** `/`
- **GET** `/:id`
- **PATCH** `/:id/publish`
- **DELETE** `/:id`

### Config endpoints
- **GET** `/roll-config/latest?batchType=odd|even`
- **GET** `/hall-config/latest`

### Student-wise seating
- **GET** `/student/:id`

### Upload class students Excel
- **POST** `/classes/upload`

`multipart/form-data` field:
- `classesFile`

Expected columns (case-insensitive):
- Roll (or ID)
- Sem (or Semester)
- Division (or Section)

---

## Uploads & Static Serving
Backend serves uploads statically:
- `/uploads` → `backend/uploads`

Common upload directories:
- `backend/uploads/classes/`
- `backend/uploads/timetables/`

---

## Run Order (Typical)
1. Start MongoDB
2. Start Backend
3. Start Frontend

---

## Notes
- CORS is configured for the React dev server: `http://localhost:3000`
- Upload endpoints expect the correct multipart/form-data field names (see each section above).

---

## License
Add your license information here (if any).
