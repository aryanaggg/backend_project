# Backend Learning Project

A small Node.js backend project for practicing the fundamentals of building REST APIs with Express and MongoDB. The current implementation focuses on a basic user-registration and authentication flow.

## Current functionality

- Express application with JSON request parsing.
- MongoDB connection through Mongoose.
- User model with unique username and email fields.
- Password hashing with bcrypt before saving.
- Password verification through a model method.
- User registration, login, and logout routes.
- Environment-based server and database configuration.

This is a learning project. The authentication flow is intentionally minimal and should not be treated as production-ready authentication.

## Tech stack

- Node.js (ES modules)
- Express 5
- MongoDB and Mongoose
- bcrypt
- dotenv
- nodemon for development

## Project structure

```text
.
├── backend/
│   └── src/
│       ├── app.js
│       ├── index.js
│       ├── config/          # MongoDB connection
│       ├── controllers/     # User request handlers
│       ├── models/          # Mongoose schemas
│       └── routes/          # API routes
└── package.json
```

## Requirements

- Node.js and npm.
- A MongoDB instance or MongoDB Atlas connection string.

## Setup

Install dependencies from the repository root:

```bash
npm install
```

Create a `.env` file in the repository root:

```dotenv
MONGODB_URI=mongodb://127.0.0.1:27017/backend_learning
PORT=8000
```

Use your own MongoDB connection string when connecting to Atlas or another MongoDB host. Keep credentials out of version control.

## Run

Development mode with automatic restart:

```bash
npm run dev
```

Start normally:

```bash
npm start
```

The server listens on port `8000` by default (or the value of `PORT`).

## API routes

All user routes are mounted under `/api/v1/users`.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/v1/users/register` | Create a user |
| POST | `/api/v1/users/login` | Verify user credentials |
| POST | `/api/v1/users/logout` | Return a logout response |

Registration and login expect JSON request bodies. For example:

```json
{
  "username": "ada",
  "email": "ada@example.com",
  "password": "change-me"
}
```

## Security note

Although passwords are hashed with bcrypt, the current implementation is a teaching prototype. It does not yet provide a complete session/token lifecycle, hardened input validation, rate limiting, or production security configuration. Review and complete the logout/session behavior before relying on it. Do not deploy this project with real user credentials as-is.

## License

The repository currently declares the ISC license in `package.json`.
