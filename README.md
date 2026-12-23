# CampusConnect

CampusConnect is a campus club and event management project built to bring everyday college activities into one place. The goal is to make it easier for students to discover events and take part, while giving coordinators, faculty and administrators a clearer way to manage the work behind them.

The project is still under development. Some parts may be incomplete, and the backend and deployment setup still need testing before this can be treated as a finished, production-ready application.

## What it aims to support

- Student, coordinator, faculty and administrator workspaces
- Club and event management
- Event registration, waiting lists and attendance
- QR-based event passes and attendance flows
- Certificates, feedback and notifications
- Help desk and lost-and-found features
- Reports, analytics and AI-assisted recommendations

The availability of each feature depends on the current implementation; this list describes the project scope, not a claim that every feature is production-ready.

## Technology

- Frontend: React, TypeScript, Vite and Material UI
- Backend: Python and Flask
- Database: MySQL
- Authentication: JWT-based authentication is part of the backend design

## Project layout

- `src/` – frontend application source
- `public/` – static frontend assets
- `backend/` – Flask API and backend modules

## Run locally

### Frontend

1. Install a current Node.js LTS release.
2. From the project root, install dependencies with `npm install`.
3. Copy `.env.example` to `.env` and set the local API base URL.
4. Start the development server with `npm run dev`.

### Backend

1. Create and activate a Python virtual environment.
2. Install dependencies with `pip install -r backend/requirements.txt`.
3. Copy `backend/.env.example` to `backend/.env`.
4. Set your own local database connection and a strong, private JWT secret.
5. Start the API from the backend directory with `python run.py`.

The backend requires a correctly configured database. Do not put real credentials in this repository.

## Security

Environment files containing passwords, database URLs, tokens or secret keys and local database files are not part of this public repository. Keep real credentials on your own machine or in your hosting provider's secret settings. Commit only example files with placeholder values.

## Current status

CampusConnect is a work in progress. This repository documents ongoing development and does not imply that the system is complete or ready for real users.
