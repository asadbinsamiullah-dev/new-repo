# Madrassa Management System

A comprehensive web-based management system for madrassa schools with role-based access for admins, teachers, students, and parents.

## Features

- **Role-Based Authentication**: Separate login portals for Admin, Teacher, Student, and Parent
- **Student Management**: Track student information, attendance, and Quranic progress
- **Teacher Management**: Manage teacher profiles, classes, and subjects
- **Parent Portal**: Parents can monitor their children's progress
- **Secure API**: JWT-based authentication for all endpoints
- **Responsive Design**: Works on desktop and mobile devices

## Tech Stack

- **Backend**: Node.js, Express.js
- **Database**: MongoDB
- **Frontend**: HTML5, CSS3, JavaScript
- **Authentication**: JWT (JSON Web Tokens)
- **Security**: bcryptjs for password hashing

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (local or cloud instance)
- npm or yarn

## Installation

1. **Clone or extract the project**
   ```bash
   cd "Entry test 2026"
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up MongoDB**
   - Make sure MongoDB is running locally on `mongodb://localhost:27017`
   - Or update the `MONGODB_URI` in `.env` file with your MongoDB connection string

4. **Configure environment variables**
   - Edit `.env` file and update:
     - `MONGODB_URI`: Your MongoDB connection string
     - `JWT_SECRET`: Change to a secure secret key
     - `PORT`: Server port (default: 5000)

## Running the Application

### Development Mode
```bash
npm run dev
```
(Requires nodemon: `npm install -D nodemon`)

### Production Mode
```bash
npm start
```

The application will be available at `http://localhost:5000`

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user (requires token)

### Students
- `GET /api/students` - Get all students (role-based)
- `POST /api/students` - Create new student (admin/teacher only)
- `GET /api/students/:id` - Get student details
- `PUT /api/students/:id` - Update student (admin/teacher only)
- `DELETE /api/students/:id` - Delete student (admin only)

### Teachers
- `GET /api/teachers` - Get all teachers
- `POST /api/teachers` - Create new teacher (admin only)
- `GET /api/teachers/:id` - Get teacher details
- `PUT /api/teachers/:id` - Update teacher (admin/teacher only)
- `DELETE /api/teachers/:id` - Delete teacher (admin only)

## User Roles

### Admin
- Full system access
- Manage teachers and students
- View all records
- System configuration

### Teacher
- View assigned classes
- Track student attendance
- Update student progress
- View class information

### Student
- View personal profile
- Check attendance
- View Quranic progress
- Access course materials

### Parent
- View children's information
- Monitor attendance
- Track Quranic progress
- Communicate with teachers

## Default Test Credentials

After registration, you can use any email/password combination to test different roles.

## Project Structure

```
Entry test 2026/
├── models/
│   ├── User.js
│   ├── Student.js
│   └── Teacher.js
├── routes/
│   ├── auth.js
│   ├── students.js
│   └── teachers.js
├── middleware/
│   └── auth.js
├── public/
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── server.js
├── .env
└── package.json
```

## Security Notes

- Always change the `JWT_SECRET` in production
- Use environment variables for sensitive data
- Implement HTTPS in production
- Add rate limiting for API endpoints
- Validate all user inputs

## Future Enhancements

- Email notifications
- SMS alerts for attendance
- Advanced reporting and analytics
- Mobile app
- Video conferencing for online classes
- Payment gateway integration
- Automated backup system

## Support

For issues or questions, please check the code comments or contact the development team.

## License

ISC
