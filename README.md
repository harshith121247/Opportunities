# Opportunities

A full-stack **MERN** campus opportunity portal for **Amrita Vishwa Vidyapeetham, Coimbatore** that connects students and faculty across projects, internships, research, hackathons, clubs, events, and competitions.

---

## Features

- **Role-Based Authentication (Student & Faculty)**
  - Separate registration and login flows for students (`@cb.students.amrita.edu`) and faculty (`@cb.amrita.edu`).
  - JWT-based authentication (`Bearer` token) with password hashing via `bcryptjs`.
- **Opportunity Discovery & Management**
  - Explore feed with category filtering (`project`, `internship`, `hackathon`, `research`, `club`, `event`, `competition`, `general`), skill tags, and pagination.
  - Create, edit, and delete opportunities from the user dashboard.
  - Save/bookmark opportunities for quick access.
- **Application & Review Workflow**
  - One-click application with status tracking (`pending`, `accepted`, `rejected`) and research/internship cooldown handling.
  - Dedicated **Applicants** view for posters to approve or reject candidates.
- **Automated Email Notifications**
  - Sends email alerts via **Nodemailer** (Gmail) when a new application is submitted and when an applicant is accepted.
- **User Profiles**
  - Student profiles include `branch`, `year`, `skills`, and `bio`.
  - Faculty profiles include `department` and `subjects`.
- **Security Hardening**
  - `helmet` HTTP security headers, `cors`, `express-rate-limit` (100 requests per 15 minutes), `express-validator`, NoSQL operator stripping (`$` / `.`), and XSS input sanitization.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19, Redux Toolkit, React Router v7, Axios, React Icons, React Toastify |
| **Backend** | Node.js, Express 5, Mongoose 9, JSON Web Tokens (`jsonwebtoken`), `bcryptjs`, Nodemailer |
| **Database** | MongoDB |
| **Tooling** | `concurrently`, `nodemon`, `dotenv` |

---

## Project Structure

```text
Opportunities/
├── backend/
│   ├── config/
│   │   ├── db.js               # MongoDB connection & applicant schema migration
│   │   └── mailer.js           # Nodemailer email templates (application & approval)
│   ├── controllers/            # Auth, user, and opportunity business logic
│   ├── middleware/             # JWT auth, role checks, validation, error handling
│   ├── models/                 # Mongoose schemas (User, Opportunity)
│   ├── routes/                 # Express API route definitions
│   └── server.js               # Express app entry point & security middleware
├── frontend/
│   ├── public/                 # Static assets
│   └── src/
│       ├── app/                # Redux store configuration
│       ├── components/         # Header, MultiSelect, Pagination, PrivateRoute
│       ├── features/           # Redux slices & services (auth, opportunities, profile)
│       └── pages/              # Home, Explore, Login, Register, Dashboard, Applicants, Profile
└── package.json                # Root scripts for running server & client concurrently
```

---

## Getting Started

### Prerequisites

- **Node.js** (v18+ recommended) and **npm**
- **MongoDB** (local instance or MongoDB Atlas connection string)
- A **Gmail** account with an [App Password](https://support.google.com/accounts/answer/185833) for Nodemailer notifications

### 1. Clone the Repository

```bash
git clone https://github.com/harshith121247/Opportunities.git
cd Opportunities
```

### 2. Install Dependencies

Install both root/backend dependencies and frontend dependencies:

```bash
npm install
npm install --prefix frontend
```

### 3. Configure Environment Variables

Create a `.env` file inside `backend/` (`backend/.env`):

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
MAIL_USER=your_gmail_address@gmail.com
MAIL_PASS=your_gmail_app_password
```

> **Note:** Check `frontend/package.json` (`proxy` field) if you are running the backend on a different host/port locally (e.g., `http://localhost:5000`).

### 4. Run the Application

Run both the backend server and React frontend concurrently from the root directory:

```bash
npm run dev
```

Or run them separately:

```bash
# Backend only (port 5000)
npm run server

# Frontend only (port 3000)
npm run client
```

---

## API Overview

### Auth (`/api/auth`)

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/auth/student/register` | Register a student (`@cb.students.amrita.edu`) |
| `POST` | `/api/auth/student/login` | Log in as a student |
| `POST` | `/api/auth/faculty/register` | Register a faculty member (`@cb.amrita.edu`) |
| `POST` | `/api/auth/faculty/login` | Log in as a faculty member |

### Users (`/api/users`) *(Protected)*

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/users/profile` | Get logged-in user's profile |
| `PUT` | `/api/users/profile` | Update logged-in user's profile |

### Opportunities (`/api/opportunities`) *(Protected)*

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/opportunities` | Get opportunities for the Explore feed |
| `GET` | `/api/opportunities/my` | Get opportunities posted by the current user |
| `POST` | `/api/opportunities` | Create a new opportunity |
| `PUT` | `/api/opportunities/:id` | Update an opportunity |
| `DELETE` | `/api/opportunities/:id` | Delete an opportunity |
| `PUT` | `/api/opportunities/:id/apply` | Apply to an opportunity |
| `PUT` | `/api/opportunities/save/:id` | Save or unsave an opportunity |
| `POST` | `/api/opportunities/:id/approve/:applicantId` | Approve an applicant & send email |
| `POST` | `/api/opportunities/:id/reject/:applicantId` | Reject an applicant |

---

## License

This project is licensed under the **MIT License**.
