# HarmonyV4 — Product Requirements Document
**Version**: 1.0 | **Date**: 2026-03-17
**Type**: MVP HR Management System
**Platforms**: Flutter Mobile App + Web Admin Dashboard (Nuxt.js or Next.js)
**Backend**: NestJS + PostgreSQL

---

## 1. App Overview

HarmonyV4 is a production-ready internal HR Management System for companies. It consists of:

1. **Flutter Mobile App** — for employees and managers (clock in/out, leaves, notifications)
2. **Web Admin Dashboard** — for HR/Admin (employee management, payroll, reports, settings)
3. **NestJS REST API** — backend powering both clients

The app supports **Iraqi workplace conventions**: Friday + Saturday weekend, Iraqi timezone (Asia/Baghdad), IQD currency.

---

## 2. User Roles

| Role | Access |
|------|--------|
| `Employee` | Clock in/out, view own attendance, submit leave, view payslips, notifications |
| `Manager` | All Employee access + approve/reject team leaves, view team attendance |
| `HR` | All Manager access + manage employees, payroll, departments, leave balances |
| `Admin` | All HR access + system settings, geo-fence config, audit log, user management |

---

## 3. Feature Breakdown (Vertical Slices)

### Domain 1: Authentication & IAM
**Backend:**
- `POST /api/auth/login` — email + password → JWT (access + refresh)
- `POST /api/auth/refresh` — rotate refresh token
- `POST /api/auth/logout` — invalidate token
- `POST /api/auth/forgot-password` — send reset email
- `POST /api/auth/reset-password` — with token
- JWT guard on all protected routes
- Role-based guards (`@Roles(Role.HR)`)
- Rate limiting: 5 attempts/minute on login

**Mobile:**
- Login screen (dark + light theme)
- Biometrics enable/skip screen (post first login)
- Local biometric auth (Flutter LocalAuth)

**Web:**
- `/login` page — simple centered form matching mobile gradient header design

---

### Domain 2: Organization / Departments
**Backend:**
- `GET/POST /api/departments` — list / create
- `GET/PATCH/DELETE /api/departments/:id`
- `PATCH /api/departments/:id/manager` — assign manager
- `GET /api/departments/:id/employees` — employees in dept

**Web:**
- `/dashboard/departments` — grid view of department cards
- Dept detail page with employee table
- Add/Edit department modal

---

### Domain 3: Employee Management
**Backend:**
- `GET /api/employees` — list with filters (dept, status, search)
- `POST /api/employees` — create (HR only)
- `GET /api/employees/:id` — profile
- `PATCH /api/employees/:id` — update
- `PATCH /api/employees/:id/deactivate`
- `GET /api/employees/me` — current user's profile

**Mobile:**
- Employee profile view (read-only for self)
- Team directory (accessible from Home quick access)

**Web:**
- `/dashboard/employees` — table with search/filter
- Add/Edit drawer (right panel, 480px)
- Fields: Full name, Employee ID (auto), Department, Job Title, Manager, Email, Phone, Date Joined, Employment Type, Base Salary (HR only), Leave Balance

---

### Domain 4: Attendance (Core Feature)
**Backend:**
- `POST /api/attendance/check-in` — geo-validated
  - Accepts: `{ latitude, longitude, deviceInfo }`
  - Validates distance via Haversine formula against office coords
  - Returns error if outside configurable radius (default: 150m)
  - Prevents double check-in
  - Detects potential GPS spoofing (mock location flag from device)
- `POST /api/attendance/check-out` — validates check-in exists
- `GET /api/attendance/today` — current user's today record
- `GET /api/attendance/history` — paginated, filterable by month/year
- `GET /api/attendance/admin` — all employees (Admin/HR)
- `PATCH /api/attendance/:id` — admin correction (logged to audit)
- `GET /api/attendance/report?month=&year=&dept=` — monthly report
- `GET /api/attendance/export?month=&year=` → CSV

**Attendance Status Logic:**
- `PRESENT`: checked in within grace period
- `LATE`: checked in > N minutes after start time (configurable, default 15min)
- `ABSENT`: no check-in by end of day
- `HALF_DAY`: total worked hours < half work day (configurable, default 4h)

**Correction Requests:**
- `POST /api/attendance/correction-request`
- `GET /api/attendance/correction-requests` (admin)
- `PATCH /api/attendance/correction-requests/:id/approve|reject`

**Mobile:**
- Home screen: Today's Status card with Clock In/Out button + geo-fence status
- Attendance list (list + calendar toggle)
- Day Details screen
- Correction Request form

**Web:**
- `/dashboard/attendance` — table + calendar view
- Inline edit (admin only) + correction requests sub-tab
- Export CSV button

---

### Domain 5: Leave Management
**Backend:**
- `POST /api/leaves` — submit request
  - Validates: sufficient balance, no overlap with existing leaves, valid date range
- `GET /api/leaves/me` — own leave history
- `GET /api/leaves/balance` — current user's balance per type
- `GET /api/leaves` — all requests (Manager/HR)
- `PATCH /api/leaves/:id/approve` — with optional comment
- `PATCH /api/leaves/:id/reject` — with required comment
- `PATCH /api/leaves/:id/withdraw` — employee cancels pending
- `PATCH /api/leaves/balance/:employeeId` — HR adjusts balance (logged)
- `GET /api/leaves/on-leave-today` — employees currently on leave

**Leave Types:** `ANNUAL` | `SICK` | `EMERGENCY` | `UNPAID`

**Business Rules:**
- Working days calculation excludes Fri + Sat (Iraqi weekend)
- Balance auto-deducted on approval
- UNPAID does not use balance but flags for payroll deduction
- Cannot approve if employee already has approved leave in same period

**Mobile:**
- Leaves list (dark + light)
- Leave calendar view
- Leave Request Detail with timeline
- New Leave Request form with balance check

**Web:**
- `/dashboard/leaves` — full table with sub-tabs
- Leave Detail drawer with approve/reject + comment
- Leave Balances tab with inline edit

---

### Domain 6: Payroll (MVP)
**Backend:**
- `GET /api/payroll?month=&year=` — all employees' payroll (HR)
- `GET /api/payroll/me?month=&year=` — own payslip
- `POST /api/payroll/allowance` — add manual allowance/deduction
- `DELETE /api/payroll/allowance/:id`
- `POST /api/payroll/finalize?month=&year=` — lock payroll (logged)
- `GET /api/payroll/export?month=&year=` → CSV

**Payroll Calculation:**
- Net = Base Salary + Allowances - Deductions - Unpaid Leave Deductions
- Unpaid leave deduction = (Base Salary / 22) × unpaid leave days

**Web:**
- `/dashboard/payroll` — monthly summary + individual payslips + allowances tabs
- PDF payslip generation
- Finalize payroll action (with confirmation)

---

### Domain 7: Admin Dashboard
**Web:**
- `/dashboard` — overview with KPI cards
  - Today's attendance summary (Present / Late / Absent)
  - Late employees list
  - Employees on leave today
  - Pending leave requests with approve/reject quick actions
  - Total employees count

---

### Domain 8: Settings & Audit
**Backend:**
- `GET/PATCH /api/settings` — system settings (Admin only)
  - officeLatitude, officeLongitude, officeRadius
  - workStartTime, workEndTime, workDays
  - lateThresholdMinutes, halfDayThresholdHours
  - annualLeaveDefault, sickLeaveDefault, emergencyLeaveDefault
- Audit log: immutable, fire-and-forget
  - Events: `ATTENDANCE_OVERRIDE`, `LEAVE_APPROVED`, `LEAVE_REJECTED`, `SALARY_UPDATED`, `LEAVE_BALANCE_ADJUSTED`, `USER_ROLE_CHANGED`, `PAYROLL_FINALIZED`
- `GET /api/audit-log` — paginated, filterable (Admin only)

**Web:**
- `/dashboard/settings` — geo-fence, working hours, leave defaults, system
- `/dashboard/audit-log` — immutable table with JSON diff drawer

---

### Domain 9: Notifications
**Backend:**
- `GET /api/notifications` — user's notifications
- `PATCH /api/notifications/:id/read`
- `PATCH /api/notifications/read-all`
- `GET /api/notifications/settings`
- `PATCH /api/notifications/settings`
- Internal trigger points: leave status change, attendance exception, clock-out reminder

**Mobile:**
- Notifications feed (All / Personal / General tabs)
- Notification History
- Notification Settings with toggles
- Team panel overlay

---

## 4. Material 3 Design System

> Full spec: `figma_specs/DESIGN_SYSTEM.md`

### Theme
- **Mobile**: Dual Light/Dark (user preference, default: Dark)
- **Web Dashboard**: Light only

### Key Tokens
| Token | Dark | Light |
|-------|------|-------|
| `primary` | `#7C3AED` | `#6B4FC0` |
| `bgPrimary` | `#151515` | `#FFFFFF` |
| `bgSecondary` | `#1F1F1F` | `#F8F9FA` |
| `bgTertiary` | `#2A2A2A` | `#F1F3F4` |
| `textPrimary` | `#FFFFFF` | `#111827` |
| `textSecondary` | `#9CA3AF` | `#6B7280` |
| `teal` | `#0D9488` | `#0D9488` |

### Login Gradient
```
Linear gradient 135deg: #A78BFA → #F9A8D4 → #FDE68A
```

### Status Color System
- Present/Approved: `#22C55E` (dark text) / `#059669` (light text)
- Late/Pending: `#F59E0B` / `#D97706`
- Absent/Rejected: `#EF4444` / `#DC2626`

### Typography: Inter font family

### Fallback Rule
> **Any UI element not explicitly specified MUST use tokens from `figma_specs/DESIGN_SYSTEM.md`.**

---

## 5. Screen Inventory

### Mobile Screens (Extracted from Figma)
| Screen | NodeId | Theme | Status |
|--------|--------|-------|--------|
| Login Form | 760:9026 (dark) / 760:9027 (light) | Dual | ✅ Extracted |
| Enable Biometrics | Part of 760:9026/9027 | Dual | ✅ Extracted |
| Home Dashboard | 760:5127 | Dark | ✅ Extracted |
| Attendance List | 760:7056 (light) / 760:7148 (dark) | Dual | ✅ Extracted |
| Attendance Calendar | Part of 760:7056/7148 | Dual | ✅ Extracted |
| Attendance Day Details | Part of 760:7056 | Light | ✅ Extracted |
| Attendance Correction | Part of 760:7056 | Light | ✅ Extracted |
| Leaves List | 760:7153 (dark) / 767:7587 (light) | Dual | ✅ Extracted |
| Leaves Calendar | Part of 760:7153/767:7587 | Dual | ✅ Extracted |
| Leave Request Detail | Part of 760:7153 | Dark | ✅ Extracted |
| New Leave Request | Part of 760:7153 | Dark | ✅ Extracted |
| Notifications Feed | 846:7701 (dark) / 846:7702 (light) | Dual | ✅ Extracted |
| Notification History | Part of 846:7701 | Dark | ✅ Extracted |
| Notification Settings | Part of 846:7701 | Dark | ✅ Extracted |

### Web Dashboard Screens (AI-Generated from Mobile Theme)
| Screen | File | Status |
|--------|------|--------|
| Dashboard Overview | Dashboard_Overview.md | ✅ Generated |
| Employee Management | Dashboard_Employees.md | ✅ Generated |
| Attendance Management | Dashboard_Attendance.md | ✅ Generated |
| Leave Management | Dashboard_Leaves.md | ✅ Generated |
| Payroll | Dashboard_Payroll.md | ✅ Generated |
| Departments | Dashboard_Departments.md | ✅ Generated |
| Settings + Audit Log | Dashboard_Settings.md | ✅ Generated |

---

## 6. Technical Architecture

### Stack
- **Backend**: NestJS + Prisma ORM + PostgreSQL
- **Mobile**: Flutter 3.x + Riverpod 3 + Dio
- **Web**: Nuxt.js 3 (or Next.js 14) + Tailwind CSS + shadcn/ui
- **Auth**: JWT (access: 15min, refresh: 7 days, httpOnly cookie on web)
- **Monorepo**: pnpm workspaces

### Database Schema (Key Tables)
```
users (id, email, passwordHash, role, employeeId)
employees (id, userId, fullName, employeeId, departmentId, managerId, jobTitle, phone, dateJoined, employmentType, baseSalary, leaveBalance)
departments (id, name, managerId)
attendance_records (id, employeeId, date, checkInTime, checkOutTime, checkInLat, checkInLng, checkOutLat, checkOutLng, deviceInfo, totalHours, status, isGpsSpoofed)
attendance_corrections (id, attendanceRecordId, requestedById, correctedCheckIn, correctedCheckOut, reason, fileUrl, status)
leave_requests (id, employeeId, leaveType, fromDate, toDate, workingDays, reason, fileUrl, status, reviewedById, reviewerComment)
leave_balances (id, employeeId, leaveType, total, used, remaining, year)
payroll_records (id, employeeId, month, year, baseSalary, totalAllowances, totalDeductions, unpaidLeaveDeductions, netSalary, status)
payroll_adjustments (id, payrollRecordId, type, amount, description)
notifications (id, userId, type, title, body, isRead, createdAt)
notification_settings (id, userId, pushEnabled, soundEnabled, emailEnabled, ...)
system_settings (id, officeLatitude, officeLongitude, officeRadius, workStartTime, workEndTime, workDays, lateThresholdMinutes, halfDayThresholdHours, ...)
audit_logs (id, actorId, actorRole, action, targetEntity, targetId, beforeValue, afterValue, ipAddress, createdAt)
```

### Security
- Bcrypt password hashing (rounds: 12)
- JWT stored in httpOnly cookie (web) / secure storage (mobile)
- GPS spoofing detection: check `mockLocationsEnabled` flag from device
- Rate limiting: @nestjs/throttler (10 req/s global, 5 req/min on auth)
- Role guards on every sensitive endpoint
- Input validation: class-validator DTOs
- Audit logging for all sensitive mutations

### API Documentation
- Swagger at `/api/docs`
- All endpoints documented with DTOs and response schemas

### Environment Variables
```env
DATABASE_URL=postgresql://user:password@localhost:5432/harmonyv4
JWT_SECRET=your-super-secret-key-min-32-chars
JWT_REFRESH_SECRET=your-refresh-secret
JWT_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d
OFFICE_LAT=33.3128
OFFICE_LNG=44.3615
OFFICE_RADIUS_METERS=150
WORK_START_TIME=09:00
WORK_END_TIME=17:00
PORT=3000
NODE_ENV=production
```

---

## 7. Seed Data
- 3 departments: Engineering, HR, Operations
- 1 Admin user: admin@harmony.com / Admin@123
- 3 HR users, 5 Managers, 20 Employees
- 30 days of attendance records
- Various leave requests (pending, approved, rejected)
- Payroll records for last 2 months
