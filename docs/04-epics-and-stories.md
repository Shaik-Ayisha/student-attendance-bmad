## Student Face-Based Attendance System – Epics & User Stories

This document translates the MVP PRD into epics and user stories for implementation.

---

### Epic E1 – Authentication & Roles

**Goal**: Allow students and admins to log in securely and access the correct parts of the system.

- **US-1: Student login**
  - As a **student**, I want to log in with my email/username and password so that I can access my attendance dashboard.
- **US-2: Admin login**
  - As an **admin**, I want to log in with my email/username and password so that I can access the admin dashboard.
- **US-3: Role-based access**
  - As a **user**, I want my role (student/admin) to control what pages and APIs I can access so that the system remains secure.
- **US-4: Logout**
  - As a **user**, I want to log out so that my account cannot be misused on a shared device.

---

### Epic E2 – Student Attendance (Check-in / Check-out)

**Goal**: Enable students to mark their daily attendance using face and liveness checks.

- **US-5: Face-based check-in**
  - As a **student**, I want to perform a face-based check-in so that my presence is recorded for the day.
- **US-6: Duplicate check-in prevention**
  - As a **student**, I want the system to block multiple check-ins on the same day so that my attendance is not accidentally recorded twice.
- **US-7: Face-based check-out**
  - As a **student**, I want to perform a face-based check-out so that my exit time is recorded.
- **US-8: Duplicate check-out prevention**
  - As a **student**, I want the system to block multiple check-outs on the same day so that my exit time is stored correctly.

---

### Epic E3 – Student Self-Service Views

**Goal**: Let students see their own attendance clearly.

- **US-9: View today’s status**
  - As a **student**, I want to see my attendance status for today (not marked / checked-in / checked-out) so that I know if I have completed the process.
- **US-10: View monthly attendance**
  - As a **student**, I want to see a simple monthly table of my attendance so that I can track my presence over time.
- **US-11: View profile**
  - As a **student**, I want to view my profile (name, roll number, etc.) so that I can confirm my account details.

---

### Epic E4 – Admin Attendance Management

**Goal**: Allow admins to view and inspect attendance records.

- **US-12: View students list**
  - As an **admin**, I want to see a list of all students so that I can quickly select a student to review.
- **US-13: View attendance by date**
  - As an **admin**, I want to filter attendance records by date so that I can see who attended on a specific day.
- **US-14: View attendance by student**
  - As an **admin**, I want to filter attendance by student so that I can review an individual’s history.
- **US-15: View attendance by month**
  - As an **admin**, I want to view attendance grouped by month so that I can get a monthly overview.

---

### Epic E5 – AI/ML Verification (MVP)

**Goal**: Ensure that attendance is tied to the correct person with basic anti-spoofing.

- **US-16: Face registration**
  - As a **student**, I want my reference face to be registered in the system so that future check-ins can verify my identity.
- **US-17: Face verification on check-in**
  - As a **student**, I want the system to verify my face against my registered face so that only I can mark my attendance.
- **US-18: Basic liveness check**
  - As a **student**, I want the system to perform a basic liveness check so that photos or videos cannot easily fake my attendance.

---

### Suggested First Story to Implement

- **US-1: Student login**
  - This is a good starting point to set up:
    - Backend: Flask auth, JWT, users table.
    - Frontend: Login page, JWT storage, routing to student/admin dashboards.

