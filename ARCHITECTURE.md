# 🏗️ SYSTEM ARCHITECTURE & TECHNICAL OVERVIEW

## System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                              │
│                    (Web Browser - Frontend)                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              Modern UI (HTML/CSS/JavaScript)             │   │
│  │                                                          │   │
│  │  ┌─────────────┐  ┌──────────────┐  ┌──────────────┐   │   │
│  │  │   Login     │  │  Dashboard   │  │   Forms      │   │   │
│  │  │   Page      │  │   (Role-     │  │   (Attendance│   │   │
│  │  │             │  │    based)    │  │   Grades,    │   │   │
│  │  └─────────────┘  └──────────────┘  │   Schedule)  │   │   │
│  │                                      └──────────────┘   │   │
│  │                                                          │   │
│  │  Responsive Design: Desktop | Tablet | Mobile           │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              ↓                                    │
│                    HTTP/HTTPS Requests                           │
│                    (JSON Format)                                 │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                      API LAYER                                    │
│                  (Express.js Server)                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              REST API Endpoints (30+)                    │   │
│  │                                                          │   │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐        │   │
│  │  │   Auth     │  │  Students  │  │  Teachers  │        │   │
│  │  │ Endpoints  │  │ Endpoints  │  │ Endpoints  │        │   │
│  │  └────────────┘  └────────────┘  └────────────┘        │   │
│  │                                                          │   │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐        │   │
│  │  │ Attendance │  │   Grades   │  │ Schedule   │        │   │
│  │  │ Endpoints  │  │ Endpoints  │  │ Endpoints  │        │   │
│  │  └────────────┘  └────────────┘  └────────────┘        │   │
│  │                                                          │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              ↓                                    │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │         Middleware Layer                                 │   │
│  │                                                          │   │
│  │  ┌──────────────────────────────────────────────────┐   │   │
│  │  │  JWT Authentication & Role-Based Access Control │   │   │
│  │  │  - Token Verification                           │   │   │
│  │  │  - Role Validation                              │   │   │
│  │  │  - Permission Checking                          │   │   │
│  │  └──────────────────────────────────────────────────┘   │   │
│  │                                                          │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              ↓                                    │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │         Business Logic Layer                             │   │
│  │                                                          │   │
│  │  - Data Validation                                       │   │
│  │  - Business Rules                                        │   │
│  │  - Error Handling                                        │   │
│  │  - Response Formatting                                   │   │
│  │                                                          │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              ↓                                    │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    DATA LAYER                                     │
│                  (MongoDB Database)                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              MongoDB Collections                         │   │
│  │                                                          │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐              │   │
│  │  │  Users   │  │ Students │  │ Teachers │              │   │
│  │  │          │  │          │  │          │              │   │
│  │  │ - Auth   │  │ - Profile│  │ - Profile│              │   │
│  │  │ - Roles  │  │ - Classes│  │ - Classes│              │   │
│  │  │ - Profile│  │ - Parent │  │ - Salary │              │   │
│  │  └──────────┘  └──────────┘  └──────────┘              │   │
│  │                                                          │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐              │   │
│  │  │Attendance│  │  Grades  │  │ Schedule │              │   │
│  │  │          │  │          │  │          │              │   │
│  │  │ - Date   │  │ - Marks  │  │ - Time   │              │   │
│  │  │ - Status │  │ - Grade  │  │ - Room   │              │   │
│  │  │ - Remarks│  │ - Subject│  │ - Teacher│              │   │
│  │  └──────────┘  └──────────┘  └──────────┘              │   │
│  │                                                          │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                   │
│  Relationships:                                                   │
│  - Users ← → Students (1:1)                                      │
│  - Users ← → Teachers (1:1)                                      │
│  - Students ← → Attendance (1:Many)                              │
│  - Students ← → Grades (1:Many)                                  │
│  - Teachers ← → ClassSchedule (1:Many)                           │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Technology Stack

```
┌─────────────────────────────────────────────────────────────┐
│                    FRONTEND                                  │
├─────────────────────────────────────────────────────────────┤
│ HTML5          - Semantic markup                            │
│ CSS3           - Modern styling with gradients              │
│ JavaScript     - Vanilla JS (no frameworks)                 │
│ Font Awesome   - Icon library                               │
│ LocalStorage   - Client-side token storage                  │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    BACKEND                                   │
├─────────────────────────────────────────────────────────────┤
│ Node.js        - Runtime environment                        │
│ Express.js     - Web framework                              │
│ Mongoose       - MongoDB ODM                                │
│ bcryptjs       - Password hashing                           │
│ jsonwebtoken   - JWT authentication                         │
│ cors           - Cross-origin requests                      │
│ dotenv         - Environment variables                      │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    DATABASE                                  │
├─────────────────────────────────────────────────────────────┤
│ MongoDB        - NoSQL database                             │
│ Collections    - 6 main collections                         │
│ Indexes        - Email, Roll Number, Employee ID           │
│ Relationships  - Document references                        │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    SECURITY                                  │
├─────────────────────────────────────────────────────────────┤
│ JWT            - Token-based authentication                 │
│ bcryptjs       - Password hashing (10 rounds)               │
│ CORS           - Cross-origin protection                    │
│ RBAC           - Role-based access control                  │
│ Input Validation - Server-side validation                   │
└─────────────────────────────────────────────────────────────┘
```

---

## Data Flow Diagram

```
User Action (Frontend)
        ↓
JavaScript Event Handler
        ↓
API Request (HTTP POST/GET/PUT/DELETE)
        ↓
Express Router
        ↓
Middleware (CORS, JSON Parser)
        ↓
Authentication Middleware
  ├─ Verify JWT Token
  ├─ Extract User Info
  └─ Check Token Expiry
        ↓
Authorization Middleware
  ├─ Check User Role
  ├─ Verify Permissions
  └─ Allow/Deny Access
        ↓
Route Handler
  ├─ Validate Input
  ├─ Process Business Logic
  └─ Prepare Response
        ↓
Database Query (Mongoose)
  ├─ Find/Create/Update/Delete
  ├─ Validate Schema
  └─ Return Results
        ↓
Response Formatting
  ├─ Success Response
  ├─ Error Handling
  └─ JSON Serialization
        ↓
HTTP Response
        ↓
Frontend Handler
  ├─ Parse JSON
  ├─ Update UI
  └─ Show Notification
        ↓
User Sees Result
```

---

## Authentication Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    REGISTRATION                              │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. User fills registration form                            │
│     ├─ Name, Email, Password, Role, Phone                  │
│     └─ Confirm Password                                     │
│                                                              │
│  2. Frontend validates input                                │
│     ├─ Check password match                                 │
│     ├─ Validate email format                                │
│     └─ Check required fields                                │
│                                                              │
│  3. Send POST /api/auth/register                            │
│     └─ JSON body with user data                             │
│                                                              │
│  4. Backend validates                                       │
│     ├─ Check email uniqueness                               │
│     ├─ Validate role                                        │
│     └─ Check password strength                              │
│                                                              │
│  5. Hash password with bcryptjs                             │
│     ├─ 10 salt rounds                                       │
│     └─ Store hashed password                                │
│                                                              │
│  6. Create user in database                                 │
│     └─ Save to MongoDB                                      │
│                                                              │
│  7. Generate JWT token                                      │
│     ├─ Payload: user ID, email, role                        │
│     ├─ Secret: JWT_SECRET from .env                         │
│     └─ Expiry: 7 days                                       │
│                                                              │
│  8. Return token to frontend                                │
│     ├─ Store in localStorage                                │
│     └─ Redirect to dashboard                                │
│                                                              │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    LOGIN                                     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. User enters email and password                          │
│                                                              │
│  2. Send POST /api/auth/login                               │
│     └─ JSON body with credentials                           │
│                                                              │
│  3. Backend finds user by email                             │
│     ├─ Query MongoDB                                        │
│     └─ Return user or error                                 │
│                                                              │
│  4. Compare passwords                                       │
│     ├─ Use bcryptjs.compare()                               │
│     ├─ Hash provided password                               │
│     └─ Compare with stored hash                             │
│                                                              │
│  5. If match, generate JWT token                            │
│     ├─ Payload: user ID, email, role                        │
│     └─ Expiry: 7 days                                       │
│                                                              │
│  6. Return token to frontend                                │
│     ├─ Store in localStorage                                │
│     └─ Redirect to dashboard                                │
│                                                              │
│  7. On subsequent requests                                  │
│     ├─ Include token in Authorization header                │
│     ├─ Backend verifies token                               │
│     └─ Allow access if valid                                │
│                                                              │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    TOKEN VERIFICATION                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Every Protected Request:                                   │
│                                                              │
│  1. Extract token from Authorization header                 │
│     └─ Format: "Bearer {token}"                             │
│                                                              │
│  2. Verify token signature                                  │
│     ├─ Use JWT_SECRET                                       │
│     └─ Check if tampered                                    │
│                                                              │
│  3. Check token expiry                                      │
│     ├─ Compare with current time                            │
│     └─ Reject if expired                                    │
│                                                              │
│  4. Extract user info from token                            │
│     ├─ User ID                                              │
│     ├─ Email                                                │
│     └─ Role                                                 │
│                                                              │
│  5. Check user permissions                                  │
│     ├─ Verify role has access                               │
│     └─ Allow or deny request                                │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Role-Based Access Control (RBAC)

```
┌─────────────────────────────────────────────────────────────┐
│                    ADMIN                                     │
├─────────────────────────────────────────────────────────────┤
│ ✓ Create users (all roles)                                  │
│ ✓ Edit users (all roles)                                    │
│ ✓ Delete users (all roles)                                  │
│ ✓ View all students                                         │
│ ✓ View all teachers                                         │
│ ✓ View all attendance                                       │
│ ✓ View all grades                                           │
│ ✓ Create class schedules                                    │
│ ✓ Edit class schedules                                      │
│ ✓ Delete class schedules                                    │
│ ✓ View system statistics                                    │
│ ✓ Access admin panel                                        │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    TEACHER                                   │
├─────────────────────────────────────────────────────────────┤
│ ✓ View own profile                                          │
│ ✓ View assigned classes                                     │
│ ✓ View students in classes                                  │
│ ✓ Mark attendance for students                              │
│ ✓ Enter grades for students                                 │
│ ✓ View own class schedule                                   │
│ ✓ Update own profile                                        │
│ ✗ Create/delete users                                       │
│ ✗ View other teachers' data                                 │
│ ✗ Manage system settings                                    │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    STUDENT                                   │
├─────────────────────────────────────────────────────────────┤
│ ✓ View own profile                                          │
│ ✓ View own attendance                                       │
│ ✓ View own grades                                           │
│ ✓ View own class schedule                                   │
│ ✓ Update own profile                                        │
│ ✗ View other students' data                                 │
│ ✗ Mark attendance                                           │
│ ✗ Enter grades                                              │
│ ✗ Manage classes                                            │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    PARENT                                    │
├─────────────────────────────────────────────────────────────┤
│ ✓ View children's profiles                                  │
│ ✓ View children's attendance                                │
│ ✓ View children's grades                                    │
│ ✓ View children's class schedule                            │
│ ✓ View progress reports                                     │
│ ✓ Update own profile                                        │
│ ✗ View other children's data                                │
│ ✗ Mark attendance                                           │
│ ✗ Enter grades                                              │
│ ✗ Manage system                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Database Schema Relationships

```
Users (1) ──────────────── (1) Students
  │                           │
  │                           ├─ (1) ──────────── (Many) Attendance
  │                           │
  │                           └─ (1) ──────────── (Many) Grades
  │
  ├─ (1) ──────────────── (1) Teachers
  │                           │
  │                           └─ (1) ──────────── (Many) ClassSchedule
  │
  └─ (1) ──────────────── (Many) Students (as Parent)


Collection: Users
├─ _id (ObjectId)
├─ name (String)
├─ email (String, unique)
├─ password (String, hashed)
├─ role (String: admin/teacher/student/parent)
├─ phone (String)
├─ address (String)
└─ createdAt (Date)

Collection: Students
├─ _id (ObjectId)
├─ userId (ObjectId → Users)
├─ rollNumber (String, unique)
├─ class (String)
├─ section (String)
├─ parentId (ObjectId → Users)
├─ admissionDate (Date)
├─ quranProgress (Object)
│  ├─ surahsCompleted (Number)
│  ├─ currentSurah (String)
│  └─ memorization (Number)
└─ createdAt (Date)

Collection: Teachers
├─ _id (ObjectId)
├─ userId (ObjectId → Users)
├─ employeeId (String, unique)
├─ qualification (String)
├─ specialization (String)
├─ classesAssigned (Array of Strings)
├─ subjects (Array of Strings)
├─ joinDate (Date)
├─ salary (Number)
└─ createdAt (Date)

Collection: Attendance
├─ _id (ObjectId)
├─ studentId (ObjectId → Students)
├─ teacherId (ObjectId → Teachers)
├─ date (Date)
├─ status (String: present/absent/leave)
├─ remarks (String)
└─ createdAt (Date)

Collection: Grades
├─ _id (ObjectId)
├─ studentId (ObjectId → Students)
├─ teacherId (ObjectId → Teachers)
├─ subject (String)
├─ marks (Number: 0-100)
├─ grade (String: A/B/C/D/F)
├─ examType (String: midterm/final/quiz/assignment)
├─ remarks (String)
└─ createdAt (Date)

Collection: ClassSchedule
├─ _id (ObjectId)
├─ className (String)
├─ teacherId (ObjectId → Teachers)
├─ subject (String)
├─ dayOfWeek (String: Monday-Sunday)
├─ startTime (String: HH:MM)
├─ endTime (String: HH:MM)
├─ room (String)
├─ capacity (Number)
└─ createdAt (Date)
```

---

## Request/Response Cycle

```
CLIENT REQUEST
    ↓
┌─────────────────────────────────────────┐
│ HTTP Request                            │
│ ├─ Method: GET/POST/PUT/DELETE          │
│ ├─ URL: /api/endpoint                   │
│ ├─ Headers:                             │
│ │  ├─ Content-Type: application/json    │
│ │  └─ Authorization: Bearer {token}     │
│ └─ Body: JSON data (if POST/PUT)        │
└─────────────────────────────────────────┘
    ↓
EXPRESS SERVER
    ↓
┌─────────────────────────────────────────┐
│ 1. Parse Request                        │
│    ├─ Extract headers                   │
│    ├─ Parse JSON body                   │
│    └─ Extract URL parameters            │
└─────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────┐
│ 2. Authentication Middleware            │
│    ├─ Extract token                     │
│    ├─ Verify JWT                        │
│    └─ Attach user to request            │
└─────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────┐
│ 3. Authorization Middleware             │
│    ├─ Check user role                   │
│    ├─ Verify permissions                │
│    └─ Allow/Deny access                 │
└─────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────┐
│ 4. Route Handler                        │
│    ├─ Validate input                    │
│    ├─ Process business logic            │
│    └─ Prepare response                  │
└─────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────┐
│ 5. Database Operation                   │
│    ├─ Query MongoDB                     │
│    ├─ Validate schema                   │
│    └─ Return results                    │
└─────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────┐
│ 6. Response Formatting                  │
│    ├─ Success: 200/201                  │
│    ├─ Error: 400/401/403/500            │
│    └─ JSON body                         │
└─────────────────────────────────────────┘
    ↓
SERVER RESPONSE
    ↓
┌─────────────────────────────────────────┐
│ HTTP Response                           │
│ ├─ Status Code: 200/201/400/401/etc     │
│ ├─ Headers:                             │
│ │  └─ Content-Type: application/json    │
│ └─ Body: JSON response                  │
└─────────────────────────────────────────┘
    ↓
FRONTEND HANDLER
    ↓
┌─────────────────────────────────────────┐
│ 1. Parse Response                       │
│    ├─ Check status code                 │
│    ├─ Parse JSON                        │
│    └─ Extract data                      │
└─────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────┐
│ 2. Update UI                            │
│    ├─ Update DOM                        │
│    ├─ Refresh tables                    │
│    └─ Update forms                      │
└─────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────┐
│ 3. Show Notification                    │
│    ├─ Success alert                     │
│    ├─ Error alert                       │
│    └─ Auto-dismiss                      │
└─────────────────────────────────────────┘
    ↓
USER SEES RESULT
```

---

## Deployment Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    PRODUCTION SETUP                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Load Balancer / Reverse Proxy            │   │
│  │              (Nginx / Apache)                         │   │
│  └──────────────────────────────────────────────────────┘   │
│                         ↓                                    │
│  ┌──────────────────────────────────────────────────────┐   │
│  │           Application Servers (Node.js)              │   │
│  │                                                      │   │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐    │   │
│  │  │ Server 1   │  │ Server 2   │  │ Server 3   │    │   │
│  │  │ (Port 5000)│  │ (Port 5001)│  │ (Port 5002)│    │   │
│  │  └────────────┘  └────────────┘  └────────────┘    │   │
│  │                                                      │   │
│  └──────────────────────────────────────────────────────┘   │
│                         ↓                                    │
│  ┌──────────────────────────────────────────────────────┐   │
│  │         MongoDB Cluster (Replica Set)                │   │
│  │                                                      │   │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐    │   │
│  │  │ Primary    │  │ Secondary  │  │ Secondary  │    │   │
│  │  │ (Write)    │  │ (Read)     │  │ (Read)     │    │   │
│  │  └────────────┘  └────────────┘  └────────────┘    │   │
│  │                                                      │   │
│  └──────────────────────────────────────────────────────┘   │
│                         ↓                                    │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Backup & Monitoring                      │   │
│  │                                                      │   │
│  │  - Automated backups                                 │   │
│  │  - Health monitoring                                 │   │
│  │  - Performance metrics                               │   │
│  │  - Error logging                                     │   │
│  │                                                      │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Performance Optimization

```
Frontend Optimization:
├─ Minified CSS and JavaScript
├─ Lazy loading for images
├─ LocalStorage for token caching
├─ Efficient DOM manipulation
└─ Debounced API calls

Backend Optimization:
├─ Database indexing
│  ├─ Email (unique)
│  ├─ Roll Number (unique)
│  └─ Employee ID (unique)
├─ Query optimization
├─ Connection pooling
├─ Response compression
└─ Caching strategies

Database Optimization:
├─ Proper schema design
├─ Indexed queries
├─ Aggregation pipelines
├─ Connection pooling
└─ Regular maintenance
```

---

**This architecture ensures:**
✅ Scalability
✅ Security
✅ Performance
✅ Reliability
✅ Maintainability

---

*Architecture Documentation - Version 1.0*
*Last Updated: 2026-05-20*
