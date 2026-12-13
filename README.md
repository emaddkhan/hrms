# HRMS — Human Resource Management System

A role-based **human resource management system** for managing employees, HR staff, admins and leave requests, built with Node.js, Express, EJS and MongoDB.

Built by [Emad Khan](https://github.com/emaddkhan) as a complete backend project: authentication, role-based dashboards, leave approval workflows and profile management, all server-rendered with EJS.

## Features

### Three roles, three dashboards
- **Admin** — dashboard, view/manage all users, create users, change user roles, delete users, approve/reject leave requests, own profile with change-password
- **HR** — dashboard, employee list, employee details, approve/reject leave requests, own profile with change-password
- **Employee** — dashboard, apply for leave, own profile

### Core functionality
- Registration with profile image upload (Multer)
- Login/logout with JWT stored in cookies, passwords hashed with bcrypt
- Leave management: employees apply, HR/admin approve or reject
- Role management: admin can promote/change a user's role
- Profile pages and change-password for every role
- Flash messages and session handling (express-session + connect-flash)

## Tech stack

| Layer | Technology |
|---|---|
| Runtime | Node.js |
| Server | Express 5 |
| Views | EJS templates |
| Database | MongoDB with Mongoose |
| Auth | JWT (jsonwebtoken) + bcrypt password hashing |
| Uploads | Multer |
| Config | dotenv + node-config |

## Project structure

```
app.js                  Express app setup, sessions, route mounting
routes/
  index.js              Login, register, logout
  adminRoute.js         Admin dashboard, users, roles, leave approvals
  hrRoute.js            HR dashboard, employees, leave approvals
  employeeRoute.js      Employee dashboard, leave application
controllers/
  authController.js     Register/login logic
models/
  userModel.js          Employee/HR user schema
  adminModel.js         Admin schema
  leaveModel.js         Leave request schema
middleware/
  isLoggedIn.js         JWT cookie authentication guard
config/
  mongoose-connection.js
  multer-configration.js
  development.json      Local MongoDB URI for development
views/                  EJS pages per role (dashboards, leaves, profiles, users)
public/                 Static assets
utils/
  genrateToken.js       JWT signing helper
```

## Getting started

### Prerequisites
- Node.js (LTS) and npm
- MongoDB running locally (default `mongodb://127.0.0.1:27017`, database `HRMS`), or your own MongoDB URI in `config/development.json`

### Setup
```bash
npm install
cp .env.example .env   # then fill in your own secrets
npm start
```

### Environment variables
See [`.env.example`](.env.example):
- `JWT_SECRET` — secret used to sign login tokens
- `EXPRESS_SESSION_SECRET` — secret used for session cookies

Never commit a real `.env` file; it is listed in `.gitignore`.

## What I learned

Building this project covered the full backend loop: designing role-based access, protecting routes with middleware, modelling users/leaves in MongoDB, handling file uploads, and keeping three different user experiences (admin/HR/employee) consistent in one codebase.

## Author

**Emad Khan** — Software Engineering student & developer
- GitHub: [@emaddkhan](https://github.com/emaddkhan)
- LinkedIn: [emad-khan-38046329b](https://www.linkedin.com/in/emad-khan-38046329b/)
