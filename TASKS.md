# HarmonyV4 Backend — TASKS.md
**Stack**: Go (Gin) + GORM + PostgreSQL
**Reference**: API_CONTRACT.md | PRD.md | CONSTITUTION.md

---

## Phase 0: Project Scaffold
- [ ] 0.1 Initialize Go module (`go mod init harmonyv4`)
- [ ] 0.2 Create folder structure: `cmd/`, `internal/`, `pkg/`, `migrations/`, `docs/`
- [ ] 0.3 Install dependencies: gin, gorm, postgres driver, jwt, bcrypt, validator, swaggo, godotenv, throttler
- [ ] 0.4 Create `pkg/config/config.go` — load `.env` into typed struct
- [ ] 0.5 Create `pkg/database/database.go` — GORM connection pool + AutoMigrate trigger
- [ ] 0.6 Create `cmd/server/main.go` — gin engine, middleware, route registration
- [ ] 0.7 Create `.env.example` with all required variables
- [ ] 0.8 Create `pkg/middleware/response.go` — standard `{ success, data, message, error }` envelope helpers
- [ ] 0.9 Create `pkg/middleware/rate_limit.go` — global 10 req/s + auth 5 req/min
- [ ] 0.10 Create `pkg/middleware/cors.go`

---

## Phase 1: Database Models & Migrations
- [ ] 1.1 `internal/employee/model.go` — Employee, Department structs with GORM tags
- [ ] 1.2 `internal/auth/model.go` — User struct (id, email, passwordHash, role, employeeId FK)
- [ ] 1.3 `internal/attendance/model.go` — AttendanceRecord, AttendanceCorrection structs
- [ ] 1.4 `internal/leave/model.go` — LeaveRequest, LeaveBalance structs
- [ ] 1.5 `internal/payroll/model.go` — PayrollRecord, PayrollAdjustment structs
- [ ] 1.6 `internal/notification/model.go` — Notification, NotificationSettings structs
- [ ] 1.7 `internal/audit/model.go` — AuditLog struct (immutable — no UpdatedAt)
- [ ] 1.8 `internal/settings/model.go` — SystemSettings struct (single row)
- [ ] 1.9 Run AutoMigrate in startup, verify all tables created
- [ ] 1.10 Create `migrations/seed.go` — seed 3 departments, 1 admin, 3 HR, 5 managers, 20 employees, 30 days attendance, leave requests, payroll records

---

## Phase 2: Auth & IAM
- [ ] 2.1 `internal/auth/repository.go` — FindByEmail, CreateUser, UpdatePassword, StoreRefreshToken, RevokeRefreshToken
- [ ] 2.2 `internal/auth/service.go` — Login (bcrypt verify, issue JWT pair), Refresh, Logout, ForgotPassword, ResetPassword
- [ ] 2.3 `pkg/middleware/jwt_guard.go` — validate access token, inject user into context
- [ ] 2.4 `pkg/middleware/role_guard.go` — `RequireRole(roles ...string)` middleware
- [ ] 2.5 `internal/auth/handler.go` — POST /login, /refresh, /logout, /forgot-password, /reset-password
- [ ] 2.6 Rate limit: 5 login attempts/min per IP
- [ ] 2.7 Unit tests: login success, wrong password, expired token, role guard

---

## Phase 3: Organization (Departments & Employees)
- [ ] 3.1 `internal/department/` — repository, service, handler
  - [ ] GET /departments, POST /departments (HR), PATCH /:id, DELETE /:id, PATCH /:id/manager, GET /:id/employees
- [ ] 3.2 `internal/employee/` — repository, service, handler
  - [ ] GET /employees (with filters: dept, status, search, pagination)
  - [ ] POST /employees (HR only)
  - [ ] GET /employees/me
  - [ ] GET /employees/:id
  - [ ] PATCH /employees/:id (HR)
  - [ ] PATCH /employees/:id/deactivate (Admin)
- [ ] 3.3 Auto-generate employeeId: "EMP-" + zero-padded sequence
- [ ] 3.4 Unit tests for employee CRUD and department assignments

---

## Phase 4: Attendance (Core Feature)
- [ ] 4.1 `pkg/utils/geo.go` — Haversine distance formula
- [ ] 4.2 `pkg/utils/workday.go` — isWorkingDay (excl. Fri+Sat), calculateWorkingDays, determineStatus (PRESENT/LATE/ABSENT/HALF_DAY)
- [ ] 4.3 `internal/attendance/repository.go` — FindTodayRecord, CreateRecord, UpdateRecord, GetHistory, GetAllAdmin, GetByCorrection
- [ ] 4.4 `internal/attendance/service.go`:
  - CheckIn: validate geo-fence, detect mock location, prevent double check-in, determine LATE status
  - CheckOut: validate existing check-in, calculate total hours, determine HALF_DAY
  - GetToday, GetHistory, AdminList, AdminUpdate (with audit log)
  - GetCSVExport
- [ ] 4.5 `internal/attendance/handler.go` — all attendance endpoints per API_CONTRACT.md
- [ ] 4.6 Correction flow: POST /corrections, GET /corrections (admin), PATCH /corrections/:id/approve|reject
- [ ] 4.7 Unit tests: geo validation, mock location detection, double check-in, status calculation, half-day logic

---

## Phase 5: Leave Management
- [ ] 5.1 `pkg/utils/workday.go` — calculateLeaveDays (excl. Fri+Sat weekends)
- [ ] 5.2 `internal/leave/repository.go` — Create, FindMine, GetBalance, FindAll, UpdateStatus, UpdateBalance, FindOnLeaveToday, CheckOverlap
- [ ] 5.3 `internal/leave/service.go`:
  - Submit: validate balance, check overlap, validate date range
  - Approve: deduct balance (except UNPAID), trigger notification, audit log
  - Reject: comment required, audit log
  - Withdraw: only own pending requests
  - AdjustBalance: HR only, audit log
- [ ] 5.4 `internal/leave/handler.go` — all leave endpoints per API_CONTRACT.md
- [ ] 5.5 Unit tests: balance validation, overlap detection, working days calculation, auto-deduction

---

## Phase 6: Payroll (MVP)
- [ ] 6.1 `internal/payroll/repository.go` — GetMonthly, GetMine, CreateAdjustment, DeleteAdjustment, Finalize, GetForExport
- [ ] 6.2 `internal/payroll/service.go`:
  - Calculate net: Base + Allowances - Deductions - Unpaid deductions
  - Unpaid deduction formula: (BaseSalary / 22) × unpaidDays
  - Finalize: lock status, trigger audit log
- [ ] 6.3 `internal/payroll/handler.go` — all payroll endpoints per API_CONTRACT.md
- [ ] 6.4 CSV export: employee, base, allowances, deductions, net
- [ ] 6.5 Unit tests: net calculation, unpaid deduction formula, finalize lock

---

## Phase 7: Notifications
- [ ] 7.1 `internal/notification/repository.go` — Create, FindByUser, MarkRead, MarkAllRead, GetSettings, UpdateSettings
- [ ] 7.2 `internal/notification/service.go` — CreateNotification (internal), trigger points in leave/attendance services
- [ ] 7.3 `internal/notification/handler.go` — GET /notifications, PATCH /:id/read, /read-all, GET/PATCH /settings
- [ ] 7.4 Trigger notifications on: leave approved/rejected, attendance exception, correction approved/rejected

---

## Phase 8: Settings & Audit
- [ ] 8.1 `internal/settings/repository.go` — GetSettings, UpdateSettings (upsert single row)
- [ ] 8.2 `internal/settings/handler.go` — GET /settings, PATCH /settings (Admin)
- [ ] 8.3 `internal/audit/service.go` — Log(params) fire-and-forget goroutine
- [ ] 8.4 `internal/audit/handler.go` — GET /audit-log (paginated, filterable, Admin only)
- [ ] 8.5 Wire audit.Log() calls into: attendance edit, leave approve/reject, salary update, balance adjust, payroll finalize, role change

---

## Phase 9: API Documentation & Finalization
- [ ] 9.1 Add `@swagger` annotations to all handlers
- [ ] 9.2 Run `swag init` → generate `/docs` folder
- [ ] 9.3 Mount Swagger UI at `/api/docs`
- [ ] 9.4 Write `README.md`: setup, env vars, seed data instructions, API docs URL
- [ ] 9.5 Final integration test: full auth flow → check-in → leave submit → approve → payroll finalize
