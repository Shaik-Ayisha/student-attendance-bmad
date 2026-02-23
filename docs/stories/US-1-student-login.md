## US-1 – Student Login

### 1. Story
As a **student**, I want to log in with my email/username and password so that I can access my attendance dashboard.

### 2. Scope
- Backend:
  - User model with `email`, `password_hash`, and `role`.
  - `/auth/login` endpoint that issues a JWT on success.
  - Password hashing and verification.
- Frontend:
  - Login page with email and password fields.
  - Call `/auth/login` and store JWT on success.
  - Redirect to the correct dashboard based on role.

### 3. Acceptance Criteria
- Given a registered student with correct credentials:
  - When they submit the login form, they receive a valid JWT and are redirected to the student dashboard.
- Given incorrect credentials:
  - When they submit the login form, they see an error message, and no token is stored.
- JWT is attached to subsequent API calls (e.g., student dashboard fetch).
- Direct navigation to protected pages without a token redirects to the login page.

### 4. Backend Tasks
- [ ] Define `User` model (in `users` table) with fields: `id`, `name`, `email`, `password_hash`, `role`, `created_at`.
- [ ] Set up database connection to PostgreSQL.
- [ ] Implement password hashing (e.g., using `bcrypt` or `werkzeug.security`).
- [ ] Implement `/auth/login`:
  - [ ] Accept JSON body: `email`, `password`.
  - [ ] Verify user exists and password matches.
  - [ ] Issue JWT with user id and role.
  - [ ] Return token and basic user info.
- [ ] Add JWT middleware to protect future routes.

### 5. Frontend Tasks
- [ ] Set up React app with routing.
- [ ] Create `LoginPage` component:
  - [ ] Form with email and password fields.
  - [ ] Submit handler calling `/auth/login`.
  - [ ] Show loading and error states.
- [ ] Store JWT (e.g., `localStorage`) and user role.
- [ ] Implement basic route guard:
  - [ ] Redirect unauthenticated users to login.
  - [ ] Redirect logged-in students to `StudentDashboard`.

### 6. Testing
- [ ] Manual test: correct login → dashboard.
- [ ] Manual test: wrong password → error, stay on login.
- [ ] Manual test: open protected route without token → redirect to login.
- [ ] (Optional) Backend unit test for `/auth/login` with correct and incorrect credentials.

