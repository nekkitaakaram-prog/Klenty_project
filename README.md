# Student Mini Project Management Portal

A full-stack project tracking application designed for students to manage mini projects, tasks, and deliverables. Featuring a premium responsive UI, dark mode preference caching, sorting, real-time filters, text queries, input validations, and a robust MongoDB connection fallback to RAM memory.

---

## 🚀 Key Features

- **Task Management (CRUD)**: Create, Read, Update, and Delete project deliverables with title, description, status, and creation timestamp.
- **Dynamic Stats Dashboard**: Real-time counter metrics tracking *Total*, *Pending*, *In Progress*, and *Completed* items.
- **Search & Filters**: Instantly query titles/descriptions or filter cards by status values.
- **Interactive Sorting**: Sort results by oldest or newest timestamps.
- **Dark Mode**: Persists visual preferences in `localStorage` across page reloads.
- **Database Fallback System**: Automatically switches to an **In-Memory RAM database** if MongoDB is unavailable, guaranteeing zero launch crashes out-of-the-box.
- **Input Validation**: Client-side forms validation & Express validation middleware bounds with HTTP responses.

---

## 🛠️ Tech Stack

- **Frontend**: React (Vite), Tailwind CSS, Axios, Lucide Icons, Context API
- **Backend**: Node.js, Express.js, CORS, Dotenv, Mongoose
- **Database**: MongoDB (Primary) / In-Memory RAM Map (Fallback)

---

## 📁 Project Structure

```text
/client                 # React Vite Frontend Application
  /src
    /components         # Reusable UI components (Modal, Skeletons, TaskCards, Forms)
    /context            # Toast Notification & Light/Dark Theme Contexts
    /utils              # Axios interceptor instance
    App.jsx             # Main dashboard rendering container
    index.css           # Custom styles, web scrollbars, and tailwind directives
    main.jsx            # Context providers wrapper
/server                 # Node.js Express API Backend
  /src
    /config             # MongoDB connection and fallback hook
    /controllers        # Express endpoint controllers
    /middleware         # Input validator and global error-handling middlewares
    /models             # Mongoose Task Schema definition
    /repositories       # Database/In-Memory CRUD Repository wrapper
    /routes             # Express routing mapping
    index.js            # App entrypoint
package.json            # Root runner defining boot scripts
```

---

## ⚙️ Setup & Installation

### Prerequisites

- [Node.js](https://nodejs.org/) (v16+ recommended)
- [MongoDB](https://www.mongodb.com/) (Optional: if not running or installed, the application will fallback to **In-Memory Mode** automatically)

### Step 1: Clone or Open Workspace
Ensure all files are placed in the root directory.

### Step 2: Configure Environments

#### Backend (`/server/.env`)
Create a `.env` file in the `server` folder (or copy from `server/.env.example`):
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/student_projects
```

#### Frontend (`/client/.env`)
Create a `.env` file in the `client` folder (or copy from `client/.env.example`):
```env
VITE_API_URL=http://localhost:5000
```

### Step 3: Install Dependencies

From the project root directory, install all dependencies for both client, server, and runner scripts:
```bash
# Installs root runner packages
npm install

# Installs client and server sub-project packages
npm run install:all
```

---

## 🏃 Running the Application

### Option A: Run Both Client and Server Together (Recommended)
From the project root directory:
```bash
npm run dev
```
This boots up:
- Express Backend on `http://localhost:5000`
- React Vite Client on `http://localhost:5173` (or the next available port)

### Option B: Run Client and Server Separately

#### Run Backend API
```bash
cd server
npm run dev
```

#### Run Frontend Client
```bash
cd client
npm run dev
```

---

## 🧪 Testing the DB Fallback

1. **MongoDB Running**: Open the app, and the header will display `DB: MongoDB` in green. All tasks are written to your MongoDB database.
2. **MongoDB Stopped / Off**: Stop your local MongoDB service, restart the backend server, and the header will show `DB: In-Memory (Fallback)` in orange. Tasks will be stored in your server's RAM memory (refreshing/restarting server clears memory, but the app stays 100% operational).
