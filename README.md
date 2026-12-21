# Library Management System

A full-stack MERN library application for managing books, users, borrowing, reservations, and returns. It provides separate student and administrator workflows with JWT-based authentication.

## Features

- Administrator dashboard and statistics
- Student dashboard and personal borrowing information
- User management for administrators
- Book search, creation, editing, and deletion
- Borrow requests and administrator approval
- Book reservations and reservation management
- Book returns and borrowing history
- Role-based access control for administrators and students
- MongoDB Atlas cloud database integration

## Technologies Used

| Area | Technologies |
| --- | --- |
| Frontend | React 17, Material UI, Axios, React Router |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas, Mongoose |
| Authentication | JSON Web Tokens, bcrypt |
| Development tools | npm, Nodemon, Concurrently, Git |

## Application Architecture

```mermaid
flowchart LR
    Browser[React frontend] -->|HTTP and JWT| API[Express REST API]
    API -->|Mongoose models| Atlas[(MongoDB Atlas)]
    API --> Auth[JWT authentication]
    API --> Books[Books controller]
    API --> Users[Users controller]
    API --> Borrows[Borrow controller]
    API --> Reservations[Reservation controller]
```

The React client communicates with REST API routes under `/api`. Express authenticates users, authorizes administrator actions, and uses Mongoose to read and write users, books, borrows, and reservations in MongoDB Atlas.

## Project Structure

```text
library-system-mern-master/
|-- app.js                 # Express application configuration
|-- index.js               # Server entry point
|-- config/db.js           # MongoDB connection
|-- controllers/           # REST API controllers
|-- models/                # Mongoose schemas
|-- data/                  # Seed data for books and users
|-- seeder.js              # Database seeding script
|-- utils/                 # Configuration and middleware
`-- client/                # React frontend
    `-- src/
        |-- Api/          # Axios API functions
        `-- Components/   # Application screens and components
```

## Demo Accounts

These accounts are created by the database seeder.

| Role | Username | Password |
| --- | --- | --- |
| Administrator | `admin` | `admin123` |
| Student | `student` | `student123` |

## Prerequisites

- Node.js 16 or later
- npm
- A MongoDB Atlas cluster or a local MongoDB installation
- MongoDB Compass is optional for inspecting database documents

## Local Installation

### 1. Clone the repository

```powershell
git clone https://github.com/Omkar1407-knight/Library-Manage.git
cd Library-Manage
```

### 2. Install dependencies

```powershell
npm install
npm install --prefix client
```

### 3. Configure MongoDB Atlas

1. Create an Atlas database user with read/write access.
2. Add your current IP address under Atlas Network Access.
3. Copy the Node.js connection string from Atlas.
4. Create a `.env` file in the project root:

```env
MONGODB_URI=mongodb+srv://USERNAME:PASSWORD@CLUSTER.mongodb.net/library-system
SECRET=replace-with-a-long-random-secret
PORT=4000
```

Replace `USERNAME`, `PASSWORD`, and `CLUSTER` with your Atlas values. URL-encode special characters in the password. Do not commit `.env`.

For a local database, use:

```env
MONGODB_URI=mongodb://127.0.0.1:27017/library-system
SECRET=replace-with-a-local-secret
PORT=4000
```

### 4. Seed demo data

```powershell
npm run seed
```

The seeder resets and creates the demo users and the bundled book collection in the database selected by `MONGODB_URI`.

## Run the Application

Start the backend and frontend together:

```powershell
npm run dev
```

Open:

- Frontend: http://localhost:3000
- Backend: http://localhost:4000

Individual services can also be started separately:

```powershell
npm run server
npm run client
```

## Demonstration

Existing application recordings:

![Library Management System Demonstration](assets/library-management-system-1.gif)

![Library Management System Features](assets/library-management-system-2.gif)

## AI Development Experience

Code0 was used as an AI coding assistant throughout development to investigate existing code, implement fixes, improve configuration, and validate project behavior. The AI-generated changes were checked against the source code and runtime behavior before they were accepted.

Specific Code0-assisted tasks:

1. Diagnosed and corrected JWT configuration by aligning the application with the required `SECRET` environment variable.
2. Configured and tested MongoDB Atlas connection, database seeding, and persistent book storage.
3. Fixed newly-added books disappearing after refresh by synchronizing React state with fresh MongoDB API responses.
4. Removed previous-owner branding and demo identities and replaced them with neutral project branding and accounts.
5. Added Git version control, protected secrets and generated folders, created the initial commit, and pushed the project to GitHub.

## Fly.io Deployment (Later)

The GitHub Actions deployment workflow is manual to prevent accidental deployments.

Before deploying:

1. Create or verify the Fly app configured by `fly.toml`.
2. Set `MONGODB_URI` to the MongoDB Atlas connection string.
3. Set `SECRET` to a strong random JWT secret.
4. Set `PORT=4000` if it is not already configured.
5. Run the deployment only after Fly CLI authentication and deployment prerequisites are ready.

Useful Fly secret commands:

```powershell
flyctl secrets set MONGODB_URI="mongodb+srv://USERNAME:PASSWORD@CLUSTER.mongodb.net/library-system"
flyctl secrets set SECRET="replace-with-a-long-random-secret"
flyctl secrets set PORT="4000"
flyctl deploy
```

Do not put real credentials in `fly.toml`, GitHub repository files, or this README.

## Security Notes

- Never commit `.env` or database credentials.
- Use a strong, unique value for `SECRET`.
- Restrict Atlas Network Access to trusted IP addresses where possible.
- Change demo passwords before using this project as a real deployment.
