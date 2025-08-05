# Task Management System

A comprehensive task management application built with the MERN stack (MongoDB, Express.js, React.js, Node.js).

## Features

- **User Authentication**: Secure login and registration system
- **Dashboard**: Overview of tasks, projects, and team performance
- **Task Management**: Create, update, and track task progress
- **Project Management**: Organize tasks by projects
- **Employee Management**: Manage team members and their roles
- **Attendance Tracking**: Monitor employee attendance
- **Timesheet Management**: Track work hours and time spent on tasks
- **Real-time Updates**: Live updates for task status changes

## Tech Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web application framework
- **MongoDB** - Database
- **JWT** - Authentication
- **bcryptjs** - Password hashing

### Frontend
- **React.js** - User interface library
- **CSS3** - Styling
- **JavaScript (ES6+)** - Programming language

## Project Structure

```
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── middleware/
│   │   └── auth.js
│   ├── models/
│   │   ├── attendances.js
│   │   ├── employees.js
│   │   ├── projects.js
│   │   ├── tasks.js
│   │   ├── timesheets.js
│   │   └── users.js
│   ├── routes/
│   │   ├── attendance.js
│   │   ├── auth.js
│   │   ├── dashboard.js
│   │   ├── employee.js
│   │   ├── project.js
│   │   ├── task.js
│   │   └── timesheet.js
│   └── app.js
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── navbar/
│   │   │   └── sidenav/
│   │   ├── layouts/
│   │   │   ├── attendance/
│   │   │   ├── auth/
│   │   │   ├── dashboard/
│   │   │   ├── employees/
│   │   │   ├── projects/
│   │   │   ├── tasks/
│   │   │   └── timesheets/
│   │   └── assets/
│   └── package.json
└── README.md
```

## Installation

### Prerequisites
- Node.js (v14 or higher)
- MongoDB
- npm or yarn

### Backend Setup
1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the backend directory with your configuration:
   ```
   PORT=5000
   MONGODB_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret
   ```

4. Start the server:
   ```bash
   npm start
   ```

### Frontend Setup
1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm start
   ```

## Usage

1. Open your browser and go to `http://localhost:3000`
2. Register a new account or login with existing credentials
3. Start managing your tasks, projects, and team

## API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login

### Tasks
- `GET /api/tasks` - Get all tasks
- `POST /api/tasks` - Create new task
- `PUT /api/tasks/:id` - Update task
- `DELETE /api/tasks/:id` - Delete task

### Projects
- `GET /api/projects` - Get all projects
- `POST /api/projects` - Create new project
- `PUT /api/projects/:id` - Update project
- `DELETE /api/projects/:id` - Delete project

### Employees
- `GET /api/employees` - Get all employees
- `POST /api/employees` - Add new employee
- `PUT /api/employees/:id` - Update employee
- `DELETE /api/employees/:id` - Delete employee

### Attendance
- `GET /api/attendance` - Get attendance records
- `POST /api/attendance` - Mark attendance

### Timesheets
- `GET /api/timesheets` - Get timesheet records
- `POST /api/timesheets` - Create timesheet entry

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License.

## Author

Mujeeb Ansari

## Deployment

### Deploying to Vercel

#### Backend Deployment
1. Install Vercel CLI:
   ```bash
   npm install -g vercel
   ```

2. Navigate to the backend directory:
   ```bash
   cd backend
   ```

3. Deploy the backend:
   ```bash
   vercel
   ```

4. Set up environment variables in Vercel dashboard:
   - `MONGODB_URI`: Your MongoDB connection string
   - `JWT_SECRET`: Your JWT secret key

#### Frontend Deployment
1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Create a `.env` file with your backend URL:
   ```
   REACT_APP_API_URL=https://your-backend-url.vercel.app
   ```

3. Deploy the frontend:
   ```bash
   vercel
   ```

### Alternative: Deploy via GitHub
1. Push your code to GitHub
2. Connect your repository to Vercel
3. Configure environment variables in Vercel dashboard
4. Deploy automatically on every push

## Support

If you have any questions or need support, please open an issue in the repository. 