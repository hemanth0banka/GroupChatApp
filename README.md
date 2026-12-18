# GroupChatApp

![CI](https://github.com/hemanth0banka/GroupChatApp/actions/workflows/ci.yml/badge.svg)

A Node.js group-chat application with authenticated routes and Socket.IO-based real-time communication.

## Overview

The application serves a browser-based interface and exposes login, user registration, chat, validation, and AI-related routes. Socket.IO is attached to the HTTP server for live communication.

## Technology Stack

- Node.js and Express 5
- Socket.IO
- MySQL with Sequelize
- JSON Web Tokens and bcrypt
- Google GenAI integration
- Brevo SDK and AWS SDK dependencies

## Repository Structure

- `routes/` — login, signup, chats, checks, and AI route modules
- `socket/` — Socket.IO setup
- `models/` and `util/` — data models and database connection
- `middlewares/` — request validation and error handling
- `public/` and `views/` — browser-facing assets and views
- `jobs/` — scheduled/archive job
- `app.js` — application and HTTP server setup

## Local Setup

1. Install a compatible Node.js runtime and MySQL.
2. Clone this repository.
3. Install dependencies with `npm install`.
4. Configure the environment values required by the database, server port, authentication, and external integrations.

> **Setup details to confirm:** the repository does not currently include a documented environment-variable template. Confirm the exact variable names and required values from the existing configuration before running the application. Do not commit credentials.

5. Start the development server with `npm start`.

The application initializes its Sequelize models and starts the HTTP server after database synchronization.

## Routes

| Route | Purpose |
|---|---|
| `/login` | Login flow |
| `/user` | User registration |
| `/home` | Main application page |
| `/ai` | AI-related route |
| `/chats` | Chat endpoints (authenticated) |
| `/check` | Validation/check endpoint (authenticated) |

Socket.IO handles the real-time communication channel. Exact event names and payload contracts should be documented after confirming the client/server event definitions.

## Notes

- External integration configuration is required for the corresponding features.
- No automated test command is configured yet.
- **TODO: confirm** the exact AI route behavior, Socket.IO event contract, environment variable names, and production deployment instructions.

## Author

Hemanth Kumar Banka — [GitHub](https://github.com/hemanth0banka)
