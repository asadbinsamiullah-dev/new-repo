# 🚀 Quick Reference Card

## Start the Application

### Windows (Batch)
```bash
Double-click: start.bat
```

### Windows (PowerShell)
```bash
.\start.ps1
```

### Manual Start
```bash
npm run dev
```

**Server URL:** `http://localhost:5000`

---

## 📝 Default Test Credentials

After registration, use these to test:

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@example.com | password123 |
| Teacher | teacher@example.com | password123 |
| Student | student@example.com | password123 |
| Parent | parent@example.com | password123 |

---

## 🎯 Key Features at a Glance

### ✅ Attendance Tracking
- Mark present/absent/leave
- Add remarks
- View history
- Filter by date

### ✅ Grade Management
- Enter marks (0-100)
- Auto-calculate grades (A-F)
- Multiple exam types
- Track progress

### ✅ Class Scheduling
- Create weekly schedules
- Assign teachers
- Set time and room
- View timetable

---

## 🔑 Important Files

| File | Purpose |
|------|---------|
| `server.js` | Main server |
| `public/index.html` | Frontend UI |
| `public/app.js` | Frontend logic |
| `public/styles.css` | Styling |
| `.env` | Configuration |
| `models/*.js` | Database schemas |
| `routes/*.js` | API endpoints |

---

## 🔐 Login Roles & Permissions

```
Admin
├── Manage users
├── View all records
├── Manage schedules
└── System admin

Teacher
├── View classes
├── Mark attendance
├── Enter grades
└── View schedule

Student
├── View profile
├── Check attendance
├── View grades
└── View schedule

Parent
├── Monitor children
├── View attendance
├── View grades
└── Track progress
```

---

## 📊 Database Models

```
User
├── name
├── email
├── password (hashed)
├── role
├── phone
└── address

Student
├── userId
├── rollNumber
├── class
├── section
├── parentId
├── admissionDate
└── quranProgress

Teacher
├── userId
├── employeeId
├── qualification
├── specialization
├── classesAssigned
├── subjects
├── joinDate
└── salary

Attendance
├── studentId
├── teacherId
├── date
├── status
└── remarks

Grade
├── studentId
├── teacherId
├── subject
├── marks
├── grade
├── examType
└── remarks

ClassSchedule
├── className
├── teacherId
├── subject
├── dayOfWeek
├── startTime
├── endTime
├── room
└── capacity
```

---

## 🌐 API Quick Reference

### Auth
```
POST   /api/auth/register
POST   /api/auth/login
GET    /api/auth/me
```

### Students
```
GET    /api/students
POST   /api/students
GET    /api/students/:id
PUT    /api/students/:id
DELETE /api/students/:id
```

### Teachers
```
GET    /api/teachers
POST   /api/teachers
GET    /api/teachers/:id
PUT    /api/teachers/:id
DELETE /api/teachers/:id
```

### Attendance ✨
```
GET    /api/attendance
POST   /api/attendance
GET    /api/attendance/student/:id
PUT    /api/attendance/:id
DELETE /api/attendance/:id
```

### Grades ✨
```
GET    /api/grades
POST   /api/grades
GET    /api/grades/student/:id
PUT    /api/grades/:id
DELETE /api/grades/:id
```

### Schedule ✨
```
GET    /api/schedule
POST   /api/schedule
GET    /api/schedule/class/:name
PUT    /api/schedule/:id
DELETE /api/schedule/:id
```

---

## 🎨 UI Color Scheme

```
Primary: #667eea (Purple)
Dark: #764ba2 (Dark Purple)
Success: #4caf50 (Green)
Danger: #f44336 (Red)
Warning: #ff9800 (Orange)
Info: #2196f3 (Blue)
Light: #f5f7fa (Light Gray)
Dark: #2c3e50 (Dark Gray)
```

---

## 📱 Responsive Breakpoints

```
Desktop: 1920px+
Tablet: 768px - 1024px
Mobile: 320px - 767px
```

---

## 🔧 Environment Variables

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/madrassa
JWT_SECRET=your_secret_key
NODE_ENV=development
```

---

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| MongoDB error | Start MongoDB with `mongod` |
| Port in use | Change PORT in `.env` |
| Login fails | Check MongoDB connection |
| Styles not loading | Clear browser cache |
| Token expired | Login again |

---

## 📚 Documentation Files

- `README.md` - Project overview
- `SETUP_GUIDE.md` - Detailed setup instructions
- `PROJECT_SUMMARY.md` - Complete feature list
- `API_TESTING.md` - API request examples
- `QUICK_REFERENCE.md` - This file

---

## ✨ What's Included

✅ Modern login interface
✅ Role-based dashboards
✅ Attendance tracking
✅ Grade management
✅ Class scheduling
✅ Responsive design
✅ JWT authentication
✅ MongoDB integration
✅ Complete API
✅ Sample data
✅ Startup scripts
✅ Full documentation

---

## 🎯 Next Steps

1. Start MongoDB
2. Run `npm run dev`
3. Open `http://localhost:5000`
4. Create test account
5. Explore features
6. Test all roles
7. Review API documentation
8. Customize as needed

---

## 📞 Support Resources

- Check `SETUP_GUIDE.md` for detailed help
- Review `API_TESTING.md` for API examples
- Check browser console (F12) for errors
- Verify MongoDB is running
- Check `.env` configuration

---

**Version:** 1.0.0
**Last Updated:** 2026-05-20
**Status:** ✅ Production Ready

🎉 **Your madrassa management system is ready to use!**
