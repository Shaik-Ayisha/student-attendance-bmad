## Student Face-Based Attendance System – MVP PRD

### 1. Vision
Build a web-based student attendance system where students mark attendance using face recognition and basic liveness detection, and admins can reliably view and manage attendance records, starting with a single center.

### 2. Users
- **Student**
  - Logs in to the system.
  - Checks in and checks out for attendance.
  - Views their own attendance history.
- **Admin**
  - Logs in to the system.
  - Views attendance across students.
  - Manages student records (at least view; full CRUD can be later).

### 3. Core Use Cases (MVP)
- **UC-1: Student login**
  - As a student, I can log in securely so I can access my attendance.
- **UC-2: Student check-in**
  - As a student, I can perform a face-based check-in so my presence is recorded for the day.
- **UC-3: Student check-out**
  - As a student, I can perform a face-based check-out so my exit time is recorded.
- **UC-4: Student view attendance**
  - As a student, I can see my daily status and a simple monthly attendance view.
- **UC-5: Admin login**
  - As an admin, I can log in securely so I can manage attendance data.
- **UC-6: Admin view attendance**
  - As an admin, I can view attendance with filters by date, student, and month.

### 4. MVP Feature List

#### 4.1 Authentication & Roles
- Email/username + password login.
- Role-based access: student, admin.
- JWT-based authentication.
- Secure logout on the frontend (clearing stored token).

#### 4.2 Student Module (MVP)
- View own profile (basic info).
- Check-in endpoint that:
  - Accepts an image from the browser.
  - Runs face verification + basic liveness.
  - Prevents duplicate check-ins for the same day.
- Check-out endpoint with similar behavior and duplicate guard.
- View:
  - Today’s attendance status (e.g., Not marked / Checked-in / Checked-out).
  - Simple monthly attendance table.

#### 4.3 Admin Module (MVP)
- View list of students (basic info).
- View attendance records with filters:
  - By date.
  - By student.
  - By month.

#### 4.4 AI / ML (MVP)
- Face detection and matching for a single registered face per student.
- Basic liveness check (simple heuristic acceptable for first version).

#### 4.5 Security (MVP)
- Password hashing.
- JWT-protected APIs for all non-public endpoints.
- Duplicate attendance guard (per student per day).

### 5. Out of Scope for MVP (Future)
- Advanced liveness / anti-spoofing techniques.
- OCR for ID cards.
- Downloadable reports (PDF/CSV).
- Complex analytics dashboards and charts.
- Full student CRUD UI (add/update/delete via rich forms).

### 6. High-Level Acceptance Criteria
- A student can:
  - Register or be created by an admin.
  - Log in and access a student dashboard.
  - Successfully check-in and check-out once per day, with duplicates prevented.
  - See a correct monthly attendance summary.
- An admin can:
  - Log in and access an admin dashboard.
  - View attendance records with working filters by date, student, and month.

