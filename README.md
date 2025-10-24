# 🚀 Job Portal - Full Stack Application

A comprehensive job portal application built with **React.js** frontend and **Node.js/Express** backend, enabling job seekers to find opportunities and recruiters to post jobs.

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Quick Start](#-quick-start)
- [Installation](#-installation)
- [Environment Variables](#-environment-variables)
- [API Endpoints](#-api-endpoints)
- [Project Structure](#-project-structure)
- [Deployment](#-deployment)
- [Contributing](#-contributing)

## ✨ Features

### For Job Seekers (Students)
- 👤 **User Authentication** - Register/Login with profile photo upload
- 🔍 **Job Search** - Search jobs by title, description, and keywords
- 📄 **Profile Management** - Update profile, upload resume, add skills
- 💼 **Job Applications** - Apply to jobs and track application status
- 📱 **Responsive Design** - Mobile-friendly interface

### For Recruiters
- 🏢 **Company Management** - Register and manage company profiles
- 📝 **Job Posting** - Create and manage job listings
- 👥 **Applicant Management** - View and manage job applications
- 📊 **Dashboard** - Admin dashboard for job and company analytics

### General Features
- 🔐 **Secure Authentication** - JWT-based authentication with HTTP-only cookies
- 📱 **Responsive UI** - Built with Tailwind CSS and Radix UI components
- 📁 **File Upload** - Cloudinary integration for image and resume uploads
- 🔄 **State Management** - Redux Toolkit with persistence
- 🎨 **Modern UI** - Clean and intuitive user interface

## 🛠 Tech Stack

### Frontend
- **React.js 18** - UI library
- **Vite** - Build tool and development server
- **Redux Toolkit** - State management
- **React Router** - Client-side routing
- **Tailwind CSS** - Utility-first CSS framework
- **Radix UI** - Unstyled, accessible UI components
- **Axios** - HTTP client
- **React Hook Form** - Form handling
- **Sonner** - Toast notifications

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB ODM
- **JWT** - Authentication tokens
- **bcryptjs** - Password hashing
- **Cloudinary** - File upload and storage
- **Multer** - File upload middleware
- **CORS** - Cross-origin resource sharing

## 🚀 Quick Start

### Prerequisites
- Node.js (v18 or higher)
- MongoDB (local or MongoDB Atlas)
- Cloudinary account for file uploads

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/job-portal.git
cd job-portal
```

### 2. Install Dependencies
```bash
# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install
```

### 3. Environment Setup
Create `.env` files in both backend and frontend directories (see [Environment Variables](#-environment-variables) section)

### 4. Start the Application
```bash
# Start backend server (from backend directory)
npm run dev

# Start frontend development server (from frontend directory)
npm run dev
```

Visit `http://localhost:5173` to view the application.

## 📦 Installation

### Backend Setup

1. **Navigate to backend directory:**
   ```bash
   cd backend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Create `.env` file:**
   ```bash
   cp .env.example .env
   ```

4. **Start development server:**
   ```bash
   npm run dev
   ```

### Frontend Setup

1. **Navigate to frontend directory:**
   ```bash
   cd frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Create `.env` file:**
   ```bash
   cp .env.example .env
   ```

4. **Start development server:**
   ```bash
   npm run dev
   ```

## 🔐 Environment Variables

### Backend Environment Variables (`backend/.env`)

```env
# Server Configuration
PORT=8000
NODE_ENV=development

# Database
MONGO_URL=mongodb://localhost:27017/jobportal
# OR MongoDB Atlas:
# MONGO_URL=mongodb+srv://username:password@cluster.mongodb.net/jobportal

# JWT Configuration
SECRET_KEY=your_super_secret_jwt_key_here
JWT_EXPIRES_IN=7d

# Cloudinary Configuration
CLOUD_NAME=your_cloudinary_cloud_name
API_KEY=your_cloudinary_api_key
API_SECRET=your_cloudinary_api_secret

# CORS Configuration
FRONTEND_URL=http://localhost:5173
```

### Frontend Environment Variables (`frontend/.env`)

```env
# API Configuration
VITE_API_END_POINT=http://localhost:8000/api/v1
```

### Required External Services

1. **MongoDB Database:**
   - Local MongoDB installation, or
   - MongoDB Atlas cloud database

2. **Cloudinary Account:**
   - Sign up at [cloudinary.com](https://cloudinary.com)
   - Get your cloud name, API key, and API secret

## 🛣 API Endpoints

### Authentication Endpoints
```
POST   /api/v1/user/register     # User registration
POST   /api/v1/user/login        # User login
GET    /api/v1/user/logout       # User logout
POST   /api/v1/user/profile/update # Update user profile
```

### Job Endpoints
```
POST   /api/v1/job               # Create new job (Recruiter only)
GET    /api/v1/job               # Get all jobs with search
GET    /api/v1/job/:id           # Get job by ID
GET    /api/v1/job/admin         # Get admin's posted jobs
```

### Company Endpoints
```
POST   /api/v1/company/register  # Register new company
GET    /api/v1/company           # Get user's companies
GET    /api/v1/company/:id       # Get company by ID
PUT    /api/v1/company/:id       # Update company
```

### Application Endpoints
```
POST   /api/v1/application/apply/:id     # Apply to job
GET    /api/v1/application/get           # Get user's applications
GET    /api/v1/application/:id/applicants # Get job applicants
PUT    /api/v1/application/status/:id    # Update application status
```

## 📁 Project Structure

```
job-portal/
├── backend/
│   ├── controllers/
│   │   ├── application.controller.js
│   │   ├── company.controller.js
│   │   ├── job.controller.js
│   │   └── user.controller.js
│   ├── middlewares/
│   │   ├── isAuthenticated.js
│   │   └── mutler.js
│   ├── models/
│   │   ├── application.model.js
│   │   ├── company.model.js
│   │   ├── job.model.js
│   │   └── user.model.js
│   ├── routes/
│   │   ├── application.route.js
│   │   ├── company.route.js
│   │   ├── job.route.js
│   │   └── user.route.js
│   ├── utils/
│   │   ├── cloudinary.js
│   │   ├── datauri.js
│   │   └── db.js
│   ├── .env
│   ├── .env.example
│   ├── index.js
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── auth/
│   │   │   │   ├── Login.jsx
│   │   │   │   └── Signup.jsx
│   │   │   ├── admin/
│   │   │   │   ├── AdminJobs.jsx
│   │   │   │   ├── Companies.jsx
│   │   │   │   ├── PostJob.jsx
│   │   │   │   └── ...
│   │   │   ├── shared/
│   │   │   │   ├── Navbar.jsx
│   │   │   │   └── Footer.jsx
│   │   │   ├── ui/
│   │   │   │   └── ... (Radix UI components)
│   │   │   └── ...
│   │   ├── redux/
│   │   │   ├── authSlice.js
│   │   │   ├── jobSlice.js
│   │   │   ├── companySlice.js
│   │   │   ├── applicationSlice.js
│   │   │   └── store.js
│   │   ├── utils/
│   │   │   └── constant.js
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── .env
│   ├── .env.example
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```

## 🙏 Acknowledgments

- [React.js](https://reactjs.org/) - Frontend framework
- [Express.js](https://expressjs.com/) - Backend framework
- [MongoDB](https://www.mongodb.com/) - Database
- [Tailwind CSS](https://tailwindcss.com/) - Styling
- [Radix UI](https://www.radix-ui.com/) - UI components
- [Cloudinary](https://cloudinary.com/) - File storage

---

**Built with ❤️ by [Muneeb khan]**
