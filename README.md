# Team Task Manager 🚀

A full-stack SaaS task management platform built with React + TypeScript + Tailwind CSS and Node.js + Express + MongoDB.

## ✨ Features

- 🔐 JWT Authentication (access + refresh tokens)
- 👥 Role-Based Access Control (Admin / Member)
- 📁 Project Management with team invitations
- 🎯 Task tracking with priorities and deadlines
- 🏄 Kanban board with drag & drop (dnd-kit)
- 📊 Dashboard with charts (Recharts)
- 🌙 Dark mode

## 🗂 Project Structure

```
Task management/
├── client/     # React + TS + Tailwind frontend (port 5173)
└── server/     # Node.js + Express + TypeScript backend (port 5000)
```

## ⚡ Quick Start

### Prerequisites
- Node.js 18+
- MongoDB (local) OR MongoDB Atlas account

### 1. Backend Setup

```bash
cd server
npm install
# Edit .env and set your MONGO_URI
npm run dev
```

The server starts at **http://localhost:5000**

### 2. Frontend Setup

```bash
cd client
npm install
npm run dev
```

The client starts at **http://localhost:5173**

### 3. Seed the Database (Optional)

```bash
cd server
npm run seed
```

**Demo accounts created by seed:**

| Role   | Email                   | Password  |
|--------|-------------------------|-----------|
| Admin  | admin@example.com       | admin123  |
| Member | sarah@example.com       | member123 |
| Member | marcus@example.com      | member123 |

## 🔧 Environment Variables

Copy `server/.env.example` to `server/.env` and fill in:

```env
MONGO_URI=mongodb://localhost:27017/team-task-manager
ACCESS_TOKEN_SECRET=your_secret_here
REFRESH_TOKEN_SECRET=your_refresh_secret_here
CLIENT_URL=http://localhost:5173
```

For MongoDB Atlas, replace MONGO_URI with your Atlas connection string.

## 🌐 API Endpoints

| Method | Endpoint                          | Description           |
|--------|-----------------------------------|-----------------------|
| POST   | /api/auth/signup                  | Register              |
| POST   | /api/auth/login                   | Login                 |
| POST   | /api/auth/refresh                 | Refresh token         |
| GET    | /api/users/me                     | Get profile           |
| GET    | /api/projects                     | List projects         |
| POST   | /api/projects                     | Create project        |
| POST   | /api/projects/:id/members         | Add member            |
| GET    | /api/tasks?projectId=...          | List tasks            |
| POST   | /api/tasks                        | Create task           |
| PATCH  | /api/tasks/:id                    | Update task           |
| GET    | /api/tasks/dashboard/stats        | Dashboard data        |

## 🚀 Deployment

### Frontend → Vercel
```bash
cd client && npm run build
# Deploy the dist/ folder to Vercel
```

### Backend → Render
1. Connect your GitHub repo on [render.com](https://render.com)
2. Set Root Directory: `server`
3. Build command: `npm install && npm run build`
4. Start command: `node dist/server.js`
5. Add all `.env` variables in Render dashboard

## 🛠 Tech Stack

| Layer      | Technology                           |
|------------|--------------------------------------|
| Frontend   | React 18, TypeScript, Vite           |
| Styling    | Tailwind CSS v3                      |
| Animations | Framer Motion                        |
| State      | Zustand                              |
| DnD        | @dnd-kit                             |
| Charts     | Recharts                             |
| Forms      | React Hook Form + Zod                |
| Backend    | Node.js, Express.js, TypeScript      |
| Database   | MongoDB + Mongoose                   |
| Auth       | JWT + Refresh Tokens                 |
| Security   | helmet, cors, bcryptjs, rate-limit   |
