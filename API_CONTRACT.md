# HarmonyV4 — API Contract
**Backend**: Go (Gin) | **Base URL**: `http://localhost:3000/api`
**Auth**: `Authorization: Bearer <access_token>` header
**Date format**: ISO 8601 (`2024-11-12T08:47:00Z`) | **Timezone**: Asia/Baghdad (UTC+3)

---

## Standard Response Envelope
```json
{
  "success": true,
  "data": { ... },
  "message": "Operation successful",
  "error": null
}
```
Error response:
```json
{
  "success": false,
  "data": null,
  "message": "Validation failed",
  "error": "email is required"
}
```

---

## Authentication

### POST /api/auth/login
```json
// Request
{ "email": "user@company.com", "password": "Secret@123" }

// Response 200
{
  "success": true,
  "data": {
    "accessToken": "eyJ...",
    "refreshToken": "eyJ...",
    "expiresIn": 900,
    "user": {
      "id": "uuid",
      "email": "user@company.com",
      "role": "EMPLOYEE",
      "employeeId": "EMP-001",
      "fullName": "Mohammed Nasser"
    }
  }
}
```

### POST /api/auth/refresh
```json
// Request
{ "refreshToken": "eyJ..." }
// Response: same as login data
```

### POST /api/auth/logout
```json
// Request: { "refreshToken": "eyJ..." }
// Response 200: { "success": true, "message": "Logged out" }
```

### POST /api/auth/forgot-password
```json
{ "email": "user@company.com" }
```

### POST /api/auth/reset-password
```json
{ "token": "reset-token", "newPassword": "NewSecret@123" }
```

---

## Employees

### GET /api/employees
Query params: `?page=1&limit=20&search=&departmentId=&status=ACTIVE`
```json
{
  "data": {
    "employees": [
      {
        "id": "uuid",
        "employeeId": "EMP-001",
        "fullName": "Mohammed Nasser",
        "email": "m.nasser@company.com",
        "phone": "+964-7XX-XXX-XXXX",
        "department": { "id": "uuid", "name": "Engineering" },
        "jobTitle": "Flutter Developer",
        "manager": { "id": "uuid", "fullName": "Ahmed Ali" },
        "employmentType": "FULL_TIME",
        "dateJoined": "2023-01-15",
        "status": "ACTIVE",
        "leaveBalance": { "annual": 12, "sick": 8, "emergency": 4, "unpaid": 0 }
      }
    ],
    "total": 48,
    "page": 1,
    "totalPages": 3
  }
}
```

### POST /api/employees  *(HR only)*
```json
{
  "fullName": "Ali Jawad",
  "email": "a.jawad@company.com",
  "phone": "+964-7XX-XXX-XXXX",
  "departmentId": "uuid",
  "jobTitle": "Back-End Developer",
  "managerId": "uuid",
  "employmentType": "FULL_TIME",
  "dateJoined": "2024-03-01",
  "baseSalary": 1500000,
  "annualLeaveBalance": 21
}
```

### GET /api/employees/me
Returns current user's employee profile (same shape as above).

### GET /api/employees/:id
### PATCH /api/employees/:id  *(HR only)*
### PATCH /api/employees/:id/deactivate  *(Admin only)*

---

## Departments

### GET /api/departments
```json
{
  "data": [
    {
      "id": "uuid",
      "name": "Engineering",
      "manager": { "id": "uuid", "fullName": "Ahmed Ali" },
      "employeeCount": 12,
      "createdAt": "2023-01-01T00:00:00Z"
    }
  ]
}
```

### POST /api/departments  *(HR only)*
```json
{ "name": "Engineering", "managerId": "uuid" }
```

### PATCH /api/departments/:id/manager  *(HR only)*
```json
{ "managerId": "uuid" }
```

### GET /api/departments/:id/employees

---

## Attendance

### POST /api/attendance/check-in
```json
// Request
{
  "latitude": 33.3128,
  "longitude": 44.3615,
  "deviceInfo": "iPhone 15 / iOS 17.2",
  "isMockLocation": false
}

// Response 200
{
  "data": {
    "id": "uuid",
    "checkInTime": "2024-11-12T08:47:00+03:00",
    "status": "LATE",
    "location": "Head Office, Baghdad",
    "distanceMeters": 45.2
  }
}

// Error 400 (outside radius)
{ "success": false, "error": "You are 320m away from the office. Must be within 150m." }

// Error 409 (double check-in)
{ "success": false, "error": "Already checked in today at 08:47 AM" }
```

### POST /api/attendance/check-out
```json
// Request: { "latitude": 33.3128, "longitude": 44.3615, "deviceInfo": "..." }
// Response: { "data": { "checkOutTime": "...", "totalHours": "8h 43m", "totalMinutes": 523 } }
```

### GET /api/attendance/today
```json
{
  "data": {
    "status": "CHECKED_IN",
    "checkInTime": "2024-11-12T08:47:00+03:00",
    "checkOutTime": null,
    "totalHours": null,
    "attendanceStatus": "LATE"
  }
}
```

### GET /api/attendance/history
Query: `?month=11&year=2024&page=1&limit=30`
```json
{
  "data": {
    "records": [
      {
        "id": "uuid",
        "date": "2024-11-12",
        "dayLabel": "Tue, Nov 12",
        "checkInTime": "08:47",
        "checkOutTime": "17:30",
        "totalHours": "8h 43m",
        "status": "LATE",
        "location": "Head Office, Baghdad",
        "method": "GPS + Wi-Fi"
      }
    ],
    "summary": { "present": 18, "late": 2, "absent": 4, "halfDay": 1 }
  }
}
```

### GET /api/attendance  *(Manager/HR — all employees)*
Query: `?month=&year=&employeeId=&departmentId=&status=&page=&limit=`

### PATCH /api/attendance/:id  *(HR/Admin only — triggers audit log)*
```json
{
  "checkInTime": "08:30",
  "checkOutTime": "17:00",
  "reason": "System error caused wrong timestamp"
}
```

### GET /api/attendance/export  *(HR/Admin)*
Query: `?month=11&year=2024&departmentId=` → Returns CSV file

### Correction Requests

#### POST /api/attendance/corrections
```json
{
  "attendanceRecordId": "uuid",
  "correctedCheckIn": "08:30",
  "correctedCheckOut": "17:00",
  "reason": "GPS error during check-in",
  "fileUrl": "https://..."
}
```

#### GET /api/attendance/corrections  *(Manager/HR)*
#### PATCH /api/attendance/corrections/:id/approve  *(Manager/HR)*
#### PATCH /api/attendance/corrections/:id/reject  *(Manager/HR)*
```json
{ "comment": "Cannot verify without proof" }
```

---

## Leave Management

### POST /api/leaves
```json
{
  "leaveType": "ANNUAL",
  "fromDate": "2024-11-12",
  "toDate": "2024-11-17",
  "reason": "Family Travel",
  "fileUrl": null
}

// Response 201
{
  "data": {
    "id": "uuid",
    "leaveType": "ANNUAL",
    "fromDate": "2024-11-12",
    "toDate": "2024-11-17",
    "workingDays": 3,
    "status": "PENDING",
    "balanceBefore": 12,
    "balanceAfter": 9
  }
}

// Error 400 (insufficient balance)
{ "success": false, "error": "Insufficient annual leave balance. Available: 2 days, Requested: 3 days." }

// Error 409 (overlap)
{ "success": false, "error": "You already have an approved leave request overlapping these dates." }
```

### GET /api/leaves/me
Query: `?month=&year=&status=&page=&limit=`

### GET /api/leaves/balance
```json
{
  "data": {
    "annual": { "total": 21, "used": 9, "remaining": 12 },
    "sick": { "total": 10, "used": 2, "remaining": 8 },
    "emergency": { "total": 4, "used": 0, "remaining": 4 },
    "unpaid": { "total": null, "used": 0, "remaining": null }
  }
}
```

### GET /api/leaves  *(Manager/HR)*
Query: `?status=PENDING&employeeId=&departmentId=&page=&limit=`

### PATCH /api/leaves/:id/approve  *(Manager/HR — triggers audit log)*
```json
{ "comment": "Approved. Have a good trip." }
```

### PATCH /api/leaves/:id/reject  *(Manager/HR — triggers audit log)*
```json
{ "comment": "Cannot approve due to team coverage." }
```

### PATCH /api/leaves/:id/withdraw  *(Employee — own pending requests only)*

### PATCH /api/leaves/balance/:employeeId  *(HR only — triggers audit log)*
```json
{ "leaveType": "ANNUAL", "adjustment": 3, "reason": "Carry-over from last year" }
```

### GET /api/leaves/on-leave-today  *(Manager/HR)*

---

## Payroll

### GET /api/payroll  *(HR only)*
Query: `?month=11&year=2024`
```json
{
  "data": [
    {
      "id": "uuid",
      "employee": { "id": "uuid", "fullName": "Mohammed Nasser", "employeeId": "EMP-001" },
      "baseSalary": 1500000,
      "totalAllowances": 200000,
      "totalDeductions": 150000,
      "unpaidLeaveDeductions": 0,
      "netSalary": 1550000,
      "status": "DRAFT",
      "month": 11,
      "year": 2024
    }
  ]
}
```

### GET /api/payroll/me  *(Employee — own payslips)*
Query: `?month=&year=`

### POST /api/payroll/adjustment  *(HR only)*
```json
{
  "employeeId": "uuid",
  "month": 11,
  "year": 2024,
  "type": "ALLOWANCE",
  "amount": 200000,
  "description": "Transportation allowance"
}
```

### DELETE /api/payroll/adjustment/:id  *(HR only)*

### POST /api/payroll/finalize  *(HR only — triggers audit log)*
```json
{ "month": 11, "year": 2024 }
```

### GET /api/payroll/export  *(HR only)*
Query: `?month=11&year=2024` → CSV

---

## Notifications

### GET /api/notifications
Query: `?category=ALL|PERSONAL|GENERAL&page=1&limit=20`
```json
{
  "data": {
    "notifications": [
      {
        "id": "uuid",
        "type": "LEAVE_APPROVED",
        "title": "Leave Approved",
        "body": "Your annual leave request for Nov. 15-17 has been approved.",
        "isRead": false,
        "createdAt": "2024-11-10T10:31:00Z"
      }
    ],
    "unreadCount": 3
  }
}
```

### PATCH /api/notifications/:id/read
### PATCH /api/notifications/read-all

### GET /api/notifications/settings
### PATCH /api/notifications/settings
```json
{
  "pushEnabled": true,
  "soundEnabled": true,
  "emailEnabled": true,
  "clockReminderMinutes": 5,
  "teamOffDaysEnabled": true
}
```

---

## Settings (Admin only)

### GET /api/settings
```json
{
  "data": {
    "officeName": "Head Office, Baghdad",
    "officeLatitude": 33.3128,
    "officeLongitude": 44.3615,
    "officeRadiusMeters": 150,
    "workStartTime": "09:00",
    "workEndTime": "17:00",
    "workDays": ["SUN","MON","TUE","WED","THU"],
    "lateThresholdMinutes": 15,
    "halfDayThresholdHours": 4,
    "annualLeaveDefault": 21,
    "sickLeaveDefault": 10,
    "emergencyLeaveDefault": 4,
    "timezone": "Asia/Baghdad",
    "currency": "IQD"
  }
}
```

### PATCH /api/settings  *(Admin only)*

---

## Audit Log (Admin only)

### GET /api/audit-log
Query: `?actorId=&action=&targetEntity=&from=&to=&page=1&limit=50`
```json
{
  "data": {
    "logs": [
      {
        "id": "uuid",
        "actorId": "uuid",
        "actorName": "Ahmed Ali",
        "actorRole": "HR",
        "action": "LEAVE_APPROVED",
        "targetEntity": "leave_requests",
        "targetId": "uuid",
        "beforeValue": { "status": "PENDING" },
        "afterValue": { "status": "APPROVED", "comment": "Approved." },
        "ipAddress": "192.168.1.1",
        "createdAt": "2024-11-10T10:31:00Z"
      }
    ],
    "total": 120
  }
}
```

---

## Enums Reference

```
Role:           EMPLOYEE | MANAGER | HR | ADMIN
AttendanceStatus: PRESENT | LATE | ABSENT | HALF_DAY
LeaveType:      ANNUAL | SICK | EMERGENCY | UNPAID
LeaveStatus:    PENDING | APPROVED | REJECTED | WITHDRAWN
PayrollStatus:  DRAFT | FINALIZED
AdjustmentType: ALLOWANCE | DEDUCTION
NotificationType: LEAVE_APPROVED | LEAVE_REJECTED | LEAVE_SUBMITTED |
                  ATTENDANCE_EXCEPTION | CLOCK_OUT_REMINDER | CORRECTION_APPROVED |
                  CORRECTION_REJECTED | PAYSLIP_AVAILABLE
AuditAction:    ATTENDANCE_OVERRIDE | LEAVE_APPROVED | LEAVE_REJECTED |
                SALARY_UPDATED | LEAVE_BALANCE_ADJUSTED | USER_ROLE_CHANGED |
                PAYROLL_FINALIZED
EmploymentType: FULL_TIME | PART_TIME | CONTRACT
```
