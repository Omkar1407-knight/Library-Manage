# Library Management System

A full-stack MERN application for managing library books, users, borrowing, reservations, and returns.

## Features

- Admin dashboard and user management
- Student dashboard
- Book inventory management
- Borrow and return workflows
- Reservation workflows
- JWT authentication

## Demo Accounts

- Admin: username `admin`, password `admin123`
- Student: username `student`, password `student123`

## Prerequisites

- Node.js
- MongoDB

## Local Setup

1. Install backend dependencies:

   ```bash
   npm install
   ```

2. Install frontend dependencies:

   ```bash
   npm install --prefix client
   ```

3. Create `.env` in the project root:

   ```makefile
   MONGODB_URI=mongodb://127.0.0.1:27017/library-system
   SECRET=your-local-jwt-secret
   PORT=4000
   ```

4. Start MongoDB and seed the database:

   ```bash
   npm run seed
   ```

5. Start the backend and frontend:

   ```bash
   npm run dev
   ```

6. Open `http://localhost:3000`.
