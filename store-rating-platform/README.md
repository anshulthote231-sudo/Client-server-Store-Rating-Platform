# Store Rating Platform

A full-stack web application for managing stores, users, and ratings with role-based access control.

## Overview

The platform includes:

- A React frontend for authentication, dashboards, store browsing, and rating workflows
- An Express API for auth, users, stores, and ratings
- A Prisma-powered PostgreSQL data layer

## Tech Stack

- Frontend: React, TypeScript, Vite, Jotai, React Router
- Backend: Node.js, Express, TypeScript
- Database: PostgreSQL, Prisma

## Project Structure

```text
client/   Frontend application
server/   API server and database layer
```

## Getting Started

### 1. Install dependencies

In separate terminals:

```bash
cd client
pnpm install
```

```bash
cd server
pnpm install
```

### 2. Configure environment variables

Create environment files as needed for the client and server.

Typical server configuration includes:

```env
DATABASE_URL=postgresql://username:password@localhost:5432/store_rating_platform
JWT_SECRET=your_jwt_secret
REFRESH_TOKEN_SECRET=your_refresh_token_secret
PORT=4000
```

If the frontend uses a configurable API base URL, point it to the running server.

## Run Locally

Start the backend:

```bash
cd server
pnpm start
```

Start the frontend:

```bash
cd client
pnpm dev
```

The frontend runs on Vite's default local port and the API runs on port `4000` unless changed in configuration.

## Core Features

- Role-based access for admin, store owner, and user accounts
- Store creation and management
- User management
- Rating submission and updates
- Dashboard views based on user role
- Auth flow with access and refresh token handling

## API Health Check

The backend exposes:

```text
GET /healthz
```

## Production Notes

- Use a managed PostgreSQL database in deployed environments
- Set strict CORS origins before production release
- Store secrets in environment variables, not source files
- Add process management and reverse proxy configuration for deployment

## License

This project is provided as application source code and can be adapted to your deployment needs.
