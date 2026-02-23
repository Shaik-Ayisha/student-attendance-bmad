## Student Face-Based Attendance System – Project Brief

### 1. Project name
Student Face-Based Attendance System

### 2. Problem
- Centers/colleges use manual or proxy attendance.
- It is easy to fake attendance and hard for admins to track real presence.

### 3. Target users
- **Students**: need a fast, simple way to mark attendance.
- **Admins**: need accurate, filterable attendance records and summaries.

### 4. Core solution
- A web app where students check-in and check-out using face recognition and basic liveness detection.
- Admins can view and manage attendance records in a central dashboard.

### 5. Primary goals for MVP
- Students:
  - Log in securely.
  - Check-in and check-out once per day.
  - See their daily status and a simple monthly view.
- Admins:
  - Log in securely.
  - View attendance by date, by student, and by month.

### 6. Tech stack
- **Frontend**: React + Tailwind CSS
- **Backend**: Flask (Python)
- **Database**: PostgreSQL
- **Auth/Security**: JWT-based authentication, password hashing, basic anti-spoof checks

### 7. Constraints and scope
- Start with a single center (not multi-institute).
- Focus on delivering a working core flow first.
- Advanced AI (strong liveness), OCR, PDFs/CSV exports, and rich analytics are out of scope for the first release.

