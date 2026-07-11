# Team Task Manager (TeamFlow)

A modern Kanban-style task management frontend I built with React,
TypeScript, Vite, and Tailwind CSS. I designed this to work with a
JWT-secured backend API and implemented real-world frontend patterns
including authentication, protected routing, API abstraction, and
environment-based configuration.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [High-Level Architecture](#high-level-architecture)
- [Authentication Flow](#authentication-flow)
- [Task Management Flow](#task-management-flow)
- [Project Structure](#project-structure)
- [Screenshots](#screenshots)
- [Environment Variables](#environment-variables)
- [Local Development Setup](#local-development-setup)
- [API Communication](#api-communication)
- [Security Considerations](#security-considerations)
- [Build and Production](#build-and-production)
- [Linting and Type Safety](#linting-and-type-safety)
- [Assumptions](#assumptions)
- [Future Improvements](#future-improvements)
- [Deployment and Infrastructure](#deployment-and-infrastructure)

---

## Overview

Team Task Manager (TeamFlow) is a single-page application (SPA) that
allows authenticated users to:

- Register and log in securely
- View tasks in a Kanban board
- Create, update, delete and move tasks across statuses
- Persist login sessions across page reloads
- Interact with a backend REST API using JWT authentication

The project is intentionally structured to resemble real production
applications, not demos or tutorials.

---

## Features

### Authentication and Authorization
- User signup and login
- JWT-based authentication
- Token persistence using localStorage
- Protected routes using a route guard
- Automatic session restoration on reload

### Task Management
- Kanban board with three statuses:
  - To Do
  - In Progress
  - Done
- Drag-and-drop task movement
- Task priorities: Low, Medium, High
- Task creation modal with validation
- Immediate UI updates after API responses

### UI and UX
- Responsive layout
- Clean modern design using Tailwind CSS
- Loading and error states
- Accessible and reusable components

---

## Tech Stack

### Frontend
- React 18
- TypeScript
- Vite
- React Router v6
- Tailwind CSS
- Lucide React (icons)

### Tooling and Quality
- ESLint (TypeScript + React rules)
- Strict TypeScript configuration
- Environment-based configuration via import.meta.env

---

## High-Level Architecture

The application follows a layered frontend architecture:

    UI Components
         |
    Pages (Routes)
         |
    Context (Authentication State)
         |
    API Service Layer
         |
    Backend REST API

Why this matters:
- UI is decoupled from business logic
- API calls are centralized
- Authentication state is globally accessible
- Easier testing, debugging and scaling

---

## Authentication Flow

1. User submits login or signup form
2. Frontend sends credentials to the backend:
   - POST /api/auth/login
   - POST /api/auth/signup
3. Backend returns:
   - JWT token
   - User object
4. Frontend:
   - Stores the token in localStorage
   - Stores user metadata
   - Updates global authentication context
5. Protected routes check authentication state before rendering

---

## Task Management Flow

1. User accesses the dashboard
2. Frontend fetches tasks: GET /api/tasks
   Tasks are grouped by status: todo, in_progress, done
3. User actions trigger:
   - POST /api/tasks
   - PUT /api/tasks/:id
   - DELETE /api/tasks/:id
4. UI updates immediately after successful API responses

All task-related API calls go through a single abstraction layer.

---

## Project Structure

    .
    |-- src
    |   |-- components     # Reusable UI components
    |   |-- contexts       # Global state (authentication)
    |   |-- pages          # Route-based pages
    |   |-- services       # API abstraction layer
    |   |-- types          # TypeScript interfaces
    |   |-- App.tsx        # Route definitions
    |   |-- main.tsx       # Application entry point
    |   └-- index.css      # Tailwind base styles
    |
    |-- index.html         # Root HTML file (Vite entry)
    |-- .env.example       # Environment variable template
    |-- nginx_config/      # Nginx server block for production
    |-- vite.config.ts
    |-- tailwind.config.js
    |-- eslint.config.js
    └-- package.json

Note: This project does not use a public/ folder. Vite serves assets
directly from index.html and the build output.

---

## Screenshots

### 1. AWS EC2 Instance
EC2 instance running on AWS (Ubuntu 24.04, t3.micro)
![EC2 Instance](screenshots/ec2-instance.png)

### 2. SSH Login to Server
Connecting to the EC2 instance via SSH from local machine
![SSH Login](screenshots/ssh-login.png)

### 3. Security Group Configuration
Inbound rules configured for HTTP (80), HTTPS (443) and SSH (22)
![Security Group](screenshots/security-group.png)

### 4. Production Build
Running npm run build to generate optimized production assets
![Build](screenshots/build-preview.png)

### 5. Application Dashboard
Kanban board running with tasks across all three columns
![Dashboard](screenshots/dashboard.png)

### 6. Nginx Running
Nginx web server active and serving the frontend on the EC2 instance
![Nginx](screenshots/nginx-running.png)

---

## Environment Variables

Environment variables are managed using Vite's import.meta.env system.

.env.example:

    VITE_API_URL=http://localhost:5000/api

Important Notes:
- Variables must start with VITE_
- .env files should never be committed
- Different environments (dev, staging, prod) should use different values

---

## Local Development Setup

### Prerequisites
- Node.js 18+
- npm (or yarn/pnpm)
- Backend API running locally or remotely

### Install Dependencies

    npm install

### Start Development Server

    npm run dev

The application will be available at: http://localhost:5173

---

## API Communication

All backend communication is handled in: src/services/api.ts

Why this approach:
- Centralized API logic
- Automatic JWT header injection
- Consistent error handling
- Easier refactoring or mocking

Each request automatically includes:
    Authorization: Bearer <JWT_TOKEN>

---

## Security Considerations

- JWT stored in localStorage
- Authorization headers added automatically
- Protected routes prevent unauthorized access
- Sensitive operations are handled server-side

For higher-security environments, HttpOnly cookies and
refresh-token rotation are recommended.

---

## Build and Production

### Create Production Build

    npm run build

This outputs static assets to: dist/

### Preview Production Build Locally

    npm run preview

The build output is compatible with:
- Nginx
- CapRover
- Cloudflare Pages
- Netlify
- Vercel (static mode)

---

## Linting and Type Safety

### Run ESLint

    npm run lint

### Run Type Checking

    npm run typecheck

TypeScript is configured in strict mode to catch issues early.

---

## Assumptions

- Backend implements JWT authentication correctly
- Backend supports CORS
- API follows REST conventions
- Users must be authenticated before accessing /dashboard

---

## Future Improvements

- Role-Based Access Control (RBAC)
- Task assignment to users
- Real-time updates using WebSockets or SSE
- Pagination and filtering
- Audit logs
- Refresh token rotation
- End-to-end testing (Playwright/Cypress)
- Dockerized frontend build
- CI/CD pipeline integration

---

## Deployment and Infrastructure

This frontend is manually deployed on an AWS EC2 (Ubuntu 24.04)
instance. The setup demonstrates hands-on experience with web
server management and cloud infrastructure.

- Web Server: Nginx
- Hosting: AWS EC2
- Process Management: Systemd
- SSL/TLS: Let's Encrypt via Certbot
- Nginx config preserved in the nginx_config/ directory

### Deployment Steps

1. Launch EC2 instance and connect via SSH

    ssh -i ~/.ssh/key.pem ubuntu@<ec2-public-ip>

2. Install Nginx on the server

    sudo apt update && sudo apt upgrade -y
    sudo apt install nginx -y

3. Build the frontend locally

    npm install
    npm run build

4. Copy build files to the server

    scp -r dist/ ubuntu@<ec2-ip>:/var/www/taskapp/

5. Configure Nginx

    sudo vim /etc/nginx/sites-available/taskapp
    sudo ln -s /etc/nginx/sites-available/taskapp /etc/nginx/sites-enabled/
    sudo nginx -t
    sudo systemctl restart nginx

6. Enable Nginx on boot

    sudo systemctl enable nginx
    sudo systemctl status nginx

---

## Author

**Anthony Chidi**

*DevOps Engineer | Cloud Engineer | Cloud Deployment*
