# workpulse
# BitFix Technology – Company Management System

A full-stack **Company Management System** developed using the MERN stack (MongoDB, Express.js, React.js, and Node.js) to simplify and streamline employee management and daily company operations.

The application provides a centralized platform for managing employee attendance, leave requests, tasks, CRM activities, and employee information with secure role-based access.
link:https://drive.google.com/drive/folders/18tIc8P-na7etK6oXW2X0D2Z1MAPoChCX?usp=drive_link
## 🚀 Features

- **Employee Management:** Manage employee profiles and information.
- **GPS-Based Attendance:** Track employee attendance using GPS location and a predefined office radius.
- **Leave Management:** Employees can submit leave requests, while managers and admins can approve or reject them.
- **Role-Based Access Control:** Separate permissions for Admin, Manager, and Staff.
- **Task Management:** Assign, track, and manage employee tasks.
- **CRM Management:** Manage customer-related information and activities.
- **Secure Authentication:** JWT-based authentication and authorization.
- **Dashboard:** Centralized dashboard for accessing relevant company information.

## 🛠️ Technology Stack

### Frontend
- React.js
- JavaScript
- CSS

### Backend
- Node.js
- Express.js
- REST APIs
- JWT Authentication

### Database
- MongoDB
- MongoDB Compass

### Tools
- Visual Studio Code
- Git
- GitHub
- Postman

## 🏗️ System Architecture

The application follows a client-server architecture:

1. **Frontend:** React.js provides the user interface.
2. **Backend:** Node.js and Express.js handle business logic and API requests.
3. **Database:** MongoDB stores employee, attendance, leave, task, and CRM information.
4. **Authentication:** JWT ensures secure authentication and role-based authorization.

## 📍 GPS Attendance Tracking

The attendance module uses GPS coordinates to verify employee locations.

- Captures the employee's current location.
- Uses the Haversine formula to calculate the distance between the employee and the designated office location.
- Validates whether the employee is within the permitted attendance radius.
- Helps prevent duplicate attendance entries.

## 🔐 User Roles

| Role | Permissions |
|---|---|
| Admin | Manage employees and company operations |
| Manager | Manage assigned employees, tasks, and leave approvals |
| Staff | Access personal attendance, leave, and tasks |

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd bitfix
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

Start the backend:

```bash
npm start
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

## 🎯 Project Objective

The main objective of this project is to digitize and simplify company operations by providing an integrated platform for employee management, attendance monitoring, leave administration, task tracking, and CRM activities.

## 👩‍💻 Developer

**Swetha T.**

Full Stack Developer | MERN Stack

---

⭐ If you find this project interesting, feel free to explore the repository and share your feedback!
