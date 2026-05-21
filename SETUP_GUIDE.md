# Madrassa Management System - Complete Setup Guide

## 🎓 Project Overview

A modern, full-featured madrassa (Islamic school) management system with role-based access control for Admins, Teachers, Students, and Parents. Includes attendance tracking, grade management, and class scheduling.

## ✨ Features

### Core Features
- ✅ Role-based authentication (Admin, Teacher, Student, Parent)
- ✅ Modern, responsive UI with gradient design
- ✅ Student management and profiles
- ✅ Teacher management and assignments
- ✅ **Attendance tracking** - Mark and view attendance records
- ✅ **Grade management** - Enter and track student grades
- ✅ **Class scheduling** - Manage weekly class schedules
- ✅ Parent portal for monitoring children
- ✅ JWT-based secure authentication
- ✅ Password hashing with bcryptjs

### User Roles

**Admin**
- Manage all users (teachers, students, parents)
- View system statistics
- Manage class schedules
- Access all records

**Teacher**
- View assigned classes
- Mark student attendance
- Enter and manage grades
- View class schedules

**Student**
- View personal profile
- Check attendance records
- View grades
- View class schedule

**Parent**
- Monitor children's information
- View children's attendance
- Track children's grades
- View progress reports

## 🛠️ Tech Stack

- **Backend**: Node.js, Express.js
- **Database**: MongoDB
- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **Authentication**: JWT (JSON Web Tokens)
- **Security**: bcryptjs for password hashing
- **Icons**: Font Awesome 6.4.0

## 📋 Prerequisites

- Node.js v14+ ([Download](https://nodejs.org/))
- MongoDB ([Download Community](https://www.mongodb.com/try/download/community) or use [MongoDB Atlas](https://www.mongodb.com/cloud/atlas))
- npm or yarn
- Modern web browser

## 🚀 Installation & Setup

### Step 1: Install Dependencies
```bash
cd "Entry test 2026"
npm install
```

### Step 2: Configure MongoDB

**Option A: Local MongoDB**
1. Download and install MongoDB Community Edition
2. Start MongoDB service:
   - Windows: `mongod` in command prompt
   - Mac: `brew services start mongodb-community`
   - Linux: `sudo systemctl start mongod`

**Option B: MongoDB Atlas (Cloud)**
1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a free account
3. Create a cluster
4. Get your connection string
5. Update `.env` file with your connection string

### Step 3: Configure Environment Variables

Edit `.env` file:
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/madrassa
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
NODE_ENV=development
```

**Important**: Change `JWT_SECRET` to a strong random string in production!

### Step 4: Start the Server

**Development Mode** (with auto-reload):
```bash
npm run dev
```

**Production Mode**:
```bash
npm start
```

Server will run on `http://localhost:5000`

## 📱 Using the Application

### First Time Setup

1. **Open browser**: Navigate to `http://localhost:5000`
2. **Create account**: Click "Create Account"
3. **Select role**: Choose from Student, Teacher, Parent, or Admin
4. **Fill details**: Enter name, email, password, phone
5. **Login**: Use your credentials to login

### Test Accounts (After Registration)

Create test accounts with different roles:
- **Admin**: admin@example.com / password123
- **Teacher**: teacher@example.com / password123
- **Student**: student@example.com / password123
- **Parent**: parent@example.com / password123

## 📚 API Endpoints

### Authentication
```
POST   /api/auth/register          - Register new user
POST   /api/auth/login             - Login user
GET    /api/auth/me                - Get current user (requires token)
```

### Students
```
GET    /api/students               - Get all students (role-based)
POST   /api/students               - Create new student (admin/teacher)
GET    /api/students/:id           - Get student details
PUT    /api/students/:id           - Update student (admin/teacher)
DELETE /api/students/:id           - Delete student (admin only)
```

### Teachers
```
GET    /api/teachers               - Get all teachers
POST   /api/teachers               - Create new teacher (admin only)
GET    /api/teachers/:id           - Get teacher details
PUT    /api/teachers/:id           - Update teacher (admin/teacher)
DELETE /api/teachers/:id           - Delete teacher (admin only)
```

### Attendance
```
GET    /api/attendance             - Get attendance records (role-based)
POST   /api/attendance             - Record attendance (teacher/admin)
GET    /api/attendance/student/:id - Get student attendance
PUT    /api/attendance/:id         - Update attendance (teacher/admin)
DELETE /api/attendance/:id         - Delete attendance (admin only)
```

### Grades
```
GET    /api/grades                 - Get grades (role-based)
POST   /api/grades                 - Record grade (teacher/admin)
GET    /api/grades/student/:id     - Get student grades
PUT    /api/grades/:id             - Update grade (teacher/admin)
DELETE /api/grades/:id             - Delete grade (admin only)
```

### Class Schedule
```
GET    /api/schedule               - Get schedules (role-based)
POST   /api/schedule               - Create schedule (admin/teacher)
GET    /api/schedule/class/:name   - Get class schedule
PUT    /api/schedule/:id           - Update schedule (admin/teacher)
DELETE /api/schedule/:id           - Delete schedule (admin only)
```

## 📁 Project Structure

```
Entry test 2026/
├── models/
│   ├── User.js                 # User schema
│   ├── Student.js              # Student schema
│   ├── Teacher.js              # Teacher schema
│   ├── Attendance.js           # Attendance schema
│   ├── Grade.js                # Grade schema
│   └── ClassSchedule.js        # Class schedule schema
├── routes/
│   ├── auth.js                 # Authentication routes
│   ├── students.js             # Student routes
│   ├── teachers.js             # Teacher routes
│   ├── attendance.js           # Attendance routes
│   ├── grades.js               # Grade routes
│   └── schedule.js             # Schedule routes
├── middleware/
│   └── auth.js                 # JWT authentication middleware
├── public/
│   ├── index.html              # Main HTML file
│   ├── styles.css              # Modern CSS styles
│   └── app.js                  # Frontend JavaScript
├── server.js                   # Express server setup
├── .env                        # Environment variables
├── .gitignore                  # Git ignore file
├── package.json                # Dependencies
└── README.md                   # This file
```

## 🔐 Security Features

- ✅ Password hashing with bcryptjs (10 salt rounds)
- ✅ JWT token-based authentication
- ✅ Role-based access control (RBAC)
- ✅ Protected API endpoints
- ✅ CORS enabled for cross-origin requests
- ✅ Input validation on backend

## 🎨 UI/UX Features

- Modern gradient design with purple theme
- Responsive layout (desktop, tablet, mobile)
- Smooth animations and transitions
- Icon-based navigation
- User-friendly forms
- Real-time alerts and notifications
- Dark-friendly color scheme
- Accessible design with semantic HTML

## 🐛 Troubleshooting

### MongoDB Connection Error
```
Error: connect ECONNREFUSED 127.0.0.1:27017
```
**Solution**: Make sure MongoDB is running. Start it with `mongod` command.

### Port Already in Use
```
Error: listen EADDRINUSE: address already in use :::5000
```
**Solution**: Change PORT in `.env` or kill process using port 5000.

### CORS Error
```
Access to XMLHttpRequest blocked by CORS policy
```
**Solution**: Make sure API_URL in `app.js` matches your server URL.

### Token Expired
**Solution**: Login again to get a new token. Tokens expire after 7 days.

## 📈 Future Enhancements

- [ ] Email notifications for attendance/grades
- [ ] SMS alerts for parents
- [ ] Advanced analytics and reporting
- [ ] Mobile app (React Native/Flutter)
- [ ] Video conferencing for online classes
- [ ] Payment gateway integration
- [ ] Automated backup system
- [ ] Multi-language support
- [ ] Dark mode toggle
- [ ] Export to PDF/Excel

## 🚀 Deployment

### Deploy to Heroku

1. Install Heroku CLI
2. Login: `heroku login`
3. Create app: `heroku create your-app-name`
4. Set environment variables:
   ```bash
   heroku config:set JWT_SECRET=your_secret
   heroku config:set MONGODB_URI=your_mongodb_uri
   ```
5. Deploy: `git push heroku main`

### Deploy to AWS/Azure/DigitalOcean

1. Create a server instance
2. Install Node.js and MongoDB
3. Clone repository
4. Install dependencies: `npm install`
5. Set environment variables
6. Start server: `npm start`
7. Use PM2 for process management: `pm2 start server.js`

## 📞 Support & Contact

For issues, questions, or feature requests:
- Check the code comments
- Review API documentation above
- Check browser console for errors
- Verify MongoDB connection

## 📄 License

ISC License - Feel free to use and modify

## 👨‍💻 Development Tips

### Adding New Features

1. Create model in `models/` folder
2. Create routes in `routes/` folder
3. Add middleware if needed in `middleware/` folder
4. Update `server.js` to register routes
5. Update frontend in `public/app.js`
6. Test with Postman or similar tool

### Database Queries

Use MongoDB Compass to visualize your database:
1. Download [MongoDB Compass](https://www.mongodb.com/products/compass)
2. Connect to `mongodb://localhost:27017`
3. Browse collections and documents

### Testing API Endpoints

Use Postman or similar tool:
1. Download [Postman](https://www.postman.com/downloads/)
2. Create requests for each endpoint
3. Add Authorization header: `Bearer {token}`
4. Test different roles and scenarios

## 🎯 Next Steps

1. ✅ Setup MongoDB
2. ✅ Install dependencies
3. ✅ Configure `.env`
4. ✅ Start server with `npm run dev`
5. ✅ Open `http://localhost:5000`
6. ✅ Create test accounts
7. ✅ Explore different roles
8. ✅ Test attendance, grades, and scheduling features

---

**Happy coding! 🚀**
