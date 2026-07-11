# Team Task Manager (TeamFlow)

A modern Kanban-style task management frontend built with React, TypeScript, Vite, and Tailwind CSS.

This project pairs with a JWT-secured backend API and reflects the kind of frontend patterns you'd expect in a real production system — authentication, protected routing, a clean API abstraction layer, and environment-based configuration.

## Table of Contents
- [Overview](#overview)
- [Screenshots](#screenshots)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [High-Level Architecture](#high-level-architecture)
- [Authentication Flow](#authentication-flow)
- [Task Management Flow](#task-management-flow)
- [Project Structure](#project-structure)
- [Environment Variables](#environment-variables)
- [Local Development Setup](#local-development-setup)
- [API Communication](#api-communication)
- [Security Considerations](#security-considerations)
- [Build & Production](#build--production)
- [Linting & Type Safety](#linting--type-safety)
- [Assumptions](#assumptions)
- [Future Improvements](#future-improvements)
- [Deployment & Infrastructure](#deployment--infrastructure)
- [Networking & SSL Status](#networking--ssl-status)

## Overview
Team Task Manager (TeamFlow) is a single-page application (SPA) that lets authenticated users:

- Register and log in securely
- View tasks on a Kanban board
- Create, update, delete, and move tasks across statuses
- Persist login sessions across page reloads
- Interact with a backend REST API using JWT authentication

The project is built to resemble a real production application rather than a tutorial demo.

## Screenshots

**Login Page**
Secure login screen where users authenticate before accessing the dashboard.

![Login Page](screenshots/login.png)

**Kanban Dashboard**
Main task board showing tasks grouped into To Do, In Progress, and Done columns.

![Kanban Dashboard](screenshots/dashboard.png)

**Task Creation Modal**
Modal used to create a new task, with fields for title, description, and priority.

![Task Creation Modal](screenshots/create-task.png)

## Features

**Authentication & Authorization**
- User signup and login
- JWT-based authentication
- Token persistence using localStorage
- Protected routes via a route guard
- Automatic session restoration on reload

**Task Management**
- Kanban board with three statuses: To Do, In Progress, Done
- Drag-and-drop task movement
- Task priorities: Low, Medium, High
- Task creation modal with validation
- Immediate UI updates after API responses

**UI & UX**
- Responsive layout
- Clean, modern design using Tailwind CSS
- Loading and error states
- Accessible, reusable components

## Tech Stack

**Frontend**
- React 18
- TypeScript
- Vite
- React Router v6
- Tailwind CSS
- Lucide React (icons)

**Tooling & Quality**
- ESLint (TypeScript + React rules)
- Strict TypeScript configuration
- Environment-based configuration via `import.meta.env`

## High-Level Architecture

The application follows a layered frontend architecture:

```
UI Components
   ↓
Pages (Routes)
   ↓
Context (Authentication State)
   ↓
API Service Layer
   ↓
Backend REST API
```

**Why this matters**
- UI is decoupled from business logic
- API calls are centralized
- Authentication state is globally accessible
- Easier to test, debug, and scale

## Authentication Flow
1. User submits the login or signup form
2. Frontend sends credentials to the backend:
   - `POST /api/auth/login`
   - `POST /api/auth/signup`
3. Backend returns a JWT token and user object
4. Frontend stores the token and user metadata, and updates global authentication context
5. Protected routes check authentication state before rendering

## Task Management Flow
1. User accesses the dashboard
2. Frontend fetches tasks: `GET /api/tasks`, grouped by status (`todo`, `in_progress`, `done`)
3. User actions trigger:
   - `POST /api/tasks`
   - `PUT /api/tasks/:id`
   - `DELETE /api/tasks/:id`
4. UI updates immediately after successful API responses

All task-related API calls go through a single abstraction layer.

## Project Structure
```
.
├── src
│   ├── components     # Reusable UI components
│   ├── contexts       # Global state (authentication)
│   ├── pages          # Route-based pages
│   ├── services       # API abstraction layer
│   ├── types          # TypeScript interfaces
│   ├── App.tsx        # Route definitions
│   ├── main.tsx       # Application entry point
│   └── index.css      # Tailwind base styles
│
├── index.html         # Root HTML file (Vite entry)
├── .env.example        # Environment variable template
├── vite.config.ts
├── tailwind.config.js
├── eslint.config.js
└── package.json
```
> Note: This project does not use a `public/` folder — Vite serves assets directly from `index.html` and the build output.

## Environment Variables
Environment variables are managed using Vite's `import.meta.env` system.

**.env.example**
```
VITE_API_URL=http://localhost:5000/api
```

**Notes**
- Variables must start with `VITE_`
- `.env` files should never be committed
- Different environments (dev, staging, prod) should use different values

## Local Development Setup

**Prerequisites**
- Node.js 18+
- npm (or yarn / pnpm)
- Backend API running locally or remotely

**Install dependencies**
```
npm install
```

**Start development server**
```
npm run dev
```
The application will be available at `http://localhost:5173`

## API Communication
All backend communication is handled in `src/services/api.ts`.

**Why this approach?**
- Centralized API logic
- Automatic JWT header injection
- Consistent error handling
- Easier refactoring or mocking

Each request automatically includes: `Authorization: Bearer <JWT_TOKEN>`

## Security Considerations
- JWT stored in localStorage
- Authorization headers added automatically
- Protected routes prevent unauthorized access
- Sensitive operations are handled server-side

For higher-security environments, HttpOnly cookies and refresh-token rotation are recommended.

## Build & Production

**Create production build**
```
npm run build
```
Outputs static assets to `dist/`

**Preview production build locally**
```
npm run preview
```

The build output is compatible with:
- CapRover
- Nginx
- Cloudflare Pages
- Netlify
- Vercel (static mode)

## Linting & Type Safety
```
npm run lint
npm run typecheck
```
TypeScript is configured in strict mode to catch issues early.

## Assumptions
- Backend implements JWT authentication correctly
- Backend supports CORS
- API follows REST conventions
- Users must be authenticated before accessing `/dashboard`

## Future Improvements
- Role-Based Access Control (RBAC)
- Task assignment to users
- Real-time updates using WebSockets or SSE
- Pagination and filtering
- Audit logs
- Refresh token rotation
- End-to-end testing (Playwright / Cypress)
- Dockerized frontend build
- CI/CD pipeline integration

## Deployment & Infrastructure
This application is manually deployed on an AWS EC2 (Ubuntu) instance. Rather than relying on a fully automated pipeline, this setup was chosen deliberately to demonstrate hands-on web server and infrastructure management.

- **Web Server:** Nginx
- **Hosting:** AWS EC2
- **Infrastructure as Code:** The Nginx server block configuration is preserved in the `/nginx_config` directory of this repository for reproducibility.

## Networking & SSL Status
The project is architected for secure production traffic.

- **Port Configuration:** The instance listens on Port 80 (HTTP) and is prepared for Port 443 (HTTPS).
- **SSL/TLS:** The Nginx configuration is ready for Let's Encrypt via Certbot.
- **Current Status:** SSL activation is pending a DNS record migration to point the domain directly at the EC2 instance. This project serves as a "production-ready" proof of concept currently operating over HTTP.

---

**Anthony Chidi**
DevOps Engineer | Cloud Engineer | Cloud Deployment
