## Student Face-Based Attendance System – Architecture

### 1. Tech Stack Overview
- **Frontend**: React + TypeScript (recommended) + Vite or CRA
- **UI**: Tailwind CSS
- **Backend**: Flask (Python)
- **Database**: PostgreSQL
- **Auth**: JWT-based authentication
- **AI/ML**: Python-based face detection, embedding, and basic liveness

### 2. High-Level System Design
- **Client (Browser)**
  - React SPA for students and admins.
  - Uses Tailwind CSS for styling.
  - Handles JWT storage, routing, and basic form validation.
- **API Server (Flask)**
  - Exposes RESTful endpoints for auth, students, and attendance.
  - Implements JWT validation middleware for protected routes.
  - Integrates with AI/ML functions for face and liveness checks.
- **Database (PostgreSQL)**
  - Stores users, students, and attendance records.
  - Optionally stores face embeddings or references to stored face images.

### 3. Data Model (Initial Draft)

#### 3.1 users
- `id` (PK)
- `name`
- `email` (unique)
- `password_hash`
- `role` (`student` or `admin`)
- `created_at`

#### 3.2 students
- `id` (PK)
- `user_id` (FK → users.id)
- `roll_no` (unique per center)
- `batch` / `class`
- `face_embedding` (JSON or vector field; can be simplified to text for MVP)
- `created_at`

#### 3.3 attendance
- `id` (PK)
- `student_id` (FK → students.id)
- `date` (date)
- `check_in_time` (timestamp, nullable)
- `check_out_time` (timestamp, nullable)
- `status` (e.g., `present`, `absent`, `late`, etc.; MVP can be simple)
- `image_ref` (path or URL to stored image, optional)
- `created_at`

### 4. API Endpoints (MVP)

#### 4.1 Auth
- `POST /auth/register` (optional for MVP UI; may be CLI/admin only)
  - Body: `name`, `email`, `password`, `role`
  - Response: created user (without password), or error.
- `POST /auth/login`
  - Body: `email`, `password`
  - Response: JWT token + basic user info + role.

#### 4.2 Student
- `GET /students/me` (role: student)
  - Returns current student profile.
- `GET /students` (role: admin)
  - Returns list of students (with pagination support later).

#### 4.3 Attendance
- `POST /attendance/check-in` (role: student)
  - Body: image (multipart/form-data) + optional metadata.
  - Behavior:
    - Validate JWT.
    - Run face match + basic liveness.
    - Ensure no existing check-in for this student on this date.
    - Create or update attendance row with `check_in_time`.
- `POST /attendance/check-out` (role: student)
  - Similar to check-in, but updates `check_out_time`.
- `GET /attendance/me` (role: student)
  - Query params: `month` = `YYYY-MM`.
  - Returns list of attendance records for the month.
- `GET /attendance` (role: admin)
  - Query params: `date`, `student_id`, `month` (any combination).
  - Returns filtered attendance records.

### 5. Security & Auth Flow
- **Password hashing**: Use a strong hashing algorithm (e.g., bcrypt).
- **JWT tokens**:
  - Issued on successful login.
  - Stored in frontend (e.g., `localStorage`) and attached as `Authorization: Bearer <token>`.
  - Validated on every protected request via Flask middleware.
- **Role checks**:
  - Certain endpoints restricted to `admin` (e.g., `GET /attendance` for all students).
  - Student endpoints scoped to the current user (e.g., `/attendance/me`).

### 6. Frontend Structure (Draft)
- `src/`
  - `components/`
  - `pages/`
    - `LoginPage`
    - `StudentDashboard`
    - `AdminDashboard`
    - `StudentAttendancePage`
    - `AdminAttendancePage`
  - `routes/` or route definitions
  - `api/` (Axios instance + API helpers)
  - `styles/` (Tailwind config)

### 7. Key Architectural Decisions (ADRs – Summary)
- Use React SPA with Tailwind for fast iteration and flexible UI.
- Use Flask + PostgreSQL because of Python AI/ML ecosystem and reliable relational storage.
- Use JWT for stateless auth, suitable for SPA + API architecture.
- Store basic face embedding or image reference in the `students` table for simpler lookup and matching in MVP.

