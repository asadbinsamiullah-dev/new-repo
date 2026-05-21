# API Testing Guide - Madrassa Management System

This file contains example API requests you can use to test the system with tools like Postman or curl.

## 🔑 Authentication

### Register a New User

**Request:**
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Ahmed Ali",
    "email": "ahmed@example.com",
    "password": "password123",
    "role": "student",
    "phone": "03001234567",
    "address": "Karachi, Pakistan"
  }'
```

**Response:**
```json
{
  "message": "User registered successfully",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "name": "Ahmed Ali",
    "email": "ahmed@example.com",
    "role": "student"
  }
}
```

### Login

**Request:**
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "ahmed@example.com",
    "password": "password123"
  }'
```

**Response:**
```json
{
  "message": "Login successful",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "name": "Ahmed Ali",
    "email": "ahmed@example.com",
    "role": "student"
  }
}
```

### Get Current User

**Request:**
```bash
curl -X GET http://localhost:5000/api/auth/me \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

**Response:**
```json
{
  "_id": "507f1f77bcf86cd799439011",
  "name": "Ahmed Ali",
  "email": "ahmed@example.com",
  "role": "student",
  "phone": "03001234567",
  "address": "Karachi, Pakistan",
  "createdAt": "2026-05-20T10:00:00.000Z"
}
```

---

## 👨‍🎓 Student Endpoints

### Create Student

**Request:**
```bash
curl -X POST http://localhost:5000/api/students \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ADMIN_TOKEN" \
  -d '{
    "userId": "507f1f77bcf86cd799439011",
    "rollNumber": "001",
    "class": "5-A",
    "section": "A",
    "parentId": "507f1f77bcf86cd799439012",
    "admissionDate": "2026-01-15",
    "quranProgress": {
      "surahsCompleted": 5,
      "currentSurah": "Al-Baqarah",
      "memorization": 50
    }
  }'
```

### Get All Students

**Request:**
```bash
curl -X GET http://localhost:5000/api/students \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Get Student by ID

**Request:**
```bash
curl -X GET http://localhost:5000/api/students/507f1f77bcf86cd799439011 \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Update Student

**Request:**
```bash
curl -X PUT http://localhost:5000/api/students/507f1f77bcf86cd799439011 \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer TEACHER_TOKEN" \
  -d '{
    "quranProgress": {
      "surahsCompleted": 6,
      "currentSurah": "Al-Imran",
      "memorization": 60
    }
  }'
```

### Delete Student

**Request:**
```bash
curl -X DELETE http://localhost:5000/api/students/507f1f77bcf86cd799439011 \
  -H "Authorization: Bearer ADMIN_TOKEN"
```

---

## 👨‍🏫 Teacher Endpoints

### Create Teacher

**Request:**
```bash
curl -X POST http://localhost:5000/api/teachers \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ADMIN_TOKEN" \
  -d '{
    "userId": "507f1f77bcf86cd799439013",
    "employeeId": "T001",
    "qualification": "Bachelor in Islamic Studies",
    "specialization": "Quran",
    "classesAssigned": ["5-A", "6-B"],
    "subjects": ["Quran", "Islamic Studies"],
    "joinDate": "2025-06-01",
    "salary": 50000
  }'
```

### Get All Teachers

**Request:**
```bash
curl -X GET http://localhost:5000/api/teachers \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Get Teacher by ID

**Request:**
```bash
curl -X GET http://localhost:5000/api/teachers/507f1f77bcf86cd799439013 \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Update Teacher

**Request:**
```bash
curl -X PUT http://localhost:5000/api/teachers/507f1f77bcf86cd799439013 \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ADMIN_TOKEN" \
  -d '{
    "salary": 55000,
    "classesAssigned": ["5-A", "6-B", "7-A"]
  }'
```

### Delete Teacher

**Request:**
```bash
curl -X DELETE http://localhost:5000/api/teachers/507f1f77bcf86cd799439013 \
  -H "Authorization: Bearer ADMIN_TOKEN"
```

---

## 📋 Attendance Endpoints

### Record Attendance

**Request:**
```bash
curl -X POST http://localhost:5000/api/attendance \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer TEACHER_TOKEN" \
  -d '{
    "studentId": "507f1f77bcf86cd799439011",
    "teacherId": "507f1f77bcf86cd799439013",
    "date": "2026-05-20",
    "status": "present",
    "remarks": "Good attendance"
  }'
```

### Get All Attendance Records

**Request:**
```bash
curl -X GET http://localhost:5000/api/attendance \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Get Student Attendance

**Request:**
```bash
curl -X GET http://localhost:5000/api/attendance/student/507f1f77bcf86cd799439011 \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Update Attendance

**Request:**
```bash
curl -X PUT http://localhost:5000/api/attendance/507f1f77bcf86cd799439014 \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer TEACHER_TOKEN" \
  -d '{
    "status": "leave",
    "remarks": "Medical leave"
  }'
```

### Delete Attendance

**Request:**
```bash
curl -X DELETE http://localhost:5000/api/attendance/507f1f77bcf86cd799439014 \
  -H "Authorization: Bearer ADMIN_TOKEN"
```

---

## 📊 Grade Endpoints

### Record Grade

**Request:**
```bash
curl -X POST http://localhost:5000/api/grades \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer TEACHER_TOKEN" \
  -d '{
    "studentId": "507f1f77bcf86cd799439011",
    "teacherId": "507f1f77bcf86cd799439013",
    "subject": "Quran",
    "marks": 85,
    "grade": "A",
    "examType": "midterm",
    "remarks": "Excellent performance"
  }'
```

### Get All Grades

**Request:**
```bash
curl -X GET http://localhost:5000/api/grades \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Get Student Grades

**Request:**
```bash
curl -X GET http://localhost:5000/api/grades/student/507f1f77bcf86cd799439011 \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Update Grade

**Request:**
```bash
curl -X PUT http://localhost:5000/api/grades/507f1f77bcf86cd799439015 \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer TEACHER_TOKEN" \
  -d '{
    "marks": 90,
    "grade": "A",
    "remarks": "Outstanding work"
  }'
```

### Delete Grade

**Request:**
```bash
curl -X DELETE http://localhost:5000/api/grades/507f1f77bcf86cd799439015 \
  -H "Authorization: Bearer ADMIN_TOKEN"
```

---

## 📅 Class Schedule Endpoints

### Create Schedule

**Request:**
```bash
curl -X POST http://localhost:5000/api/schedule \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ADMIN_TOKEN" \
  -d '{
    "className": "5-A",
    "teacherId": "507f1f77bcf86cd799439013",
    "subject": "Quran",
    "dayOfWeek": "Monday",
    "startTime": "09:00",
    "endTime": "10:00",
    "room": "Room 101",
    "capacity": 30
  }'
```

### Get All Schedules

**Request:**
```bash
curl -X GET http://localhost:5000/api/schedule \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Get Class Schedule

**Request:**
```bash
curl -X GET http://localhost:5000/api/schedule/class/5-A \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Update Schedule

**Request:**
```bash
curl -X PUT http://localhost:5000/api/schedule/507f1f77bcf86cd799439016 \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ADMIN_TOKEN" \
  -d '{
    "startTime": "09:30",
    "endTime": "10:30",
    "room": "Room 102"
  }'
```

### Delete Schedule

**Request:**
```bash
curl -X DELETE http://localhost:5000/api/schedule/507f1f77bcf86cd799439016 \
  -H "Authorization: Bearer ADMIN_TOKEN"
```

---

## 🧪 Testing with Postman

1. **Import Collection**: Copy the requests above into Postman
2. **Set Variables**: Create a variable `token` for storing JWT tokens
3. **Test Flow**:
   - Register a new user
   - Copy the token from response
   - Set `token` variable
   - Use `{{token}}` in Authorization header
   - Test other endpoints

## 📝 Sample Test Scenarios

### Scenario 1: Teacher Marking Attendance
1. Login as teacher
2. Get student list
3. Record attendance for each student
4. Verify attendance records

### Scenario 2: Entering Grades
1. Login as teacher
2. Get students in class
3. Enter grades for each student
4. Update grades if needed

### Scenario 3: Parent Monitoring
1. Login as parent
2. View children's information
3. Check attendance records
4. View grades and progress

### Scenario 4: Admin Management
1. Login as admin
2. Create new users
3. Manage class schedules
4. View system statistics

---

## 🔐 Token Management

**Token Format:**
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Token Expiry:** 7 days

**Refresh Token:** Login again to get a new token

---

## ❌ Error Responses

### 401 Unauthorized
```json
{
  "message": "Invalid token"
}
```

### 403 Forbidden
```json
{
  "message": "Access denied"
}
```

### 404 Not Found
```json
{
  "message": "Student not found"
}
```

### 500 Server Error
```json
{
  "message": "Internal server error"
}
```

---

## 💡 Tips for Testing

1. Always include `Authorization` header with token
2. Use `Content-Type: application/json` for POST/PUT requests
3. Test with different roles to verify permissions
4. Check error messages for debugging
5. Use MongoDB Compass to verify data
6. Monitor server logs for issues

---

**Happy Testing! 🚀**
