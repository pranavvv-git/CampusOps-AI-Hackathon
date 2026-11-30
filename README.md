# CampusOps AI

\<p align="center">
&#x20; \<strong>Make Every Campus Issue Visible.\</strong>
&#x20; \<br />
&#x20; A smarter way to connect students, campus services, and operations.
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Status-In%20Development-orange?style=for-the-badge](https://img.shields.io/badge/Status-In%20Development-orange?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Frontend-React%2019-blue?style=for-the-badge](https://img.shields.io/badge/Frontend-React%2019-blue?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Backend-Node.js-green?style=for-the-badge](https://img.shields.io/badge/Backend-Node.js-green?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Database-MongoDB-darkgreen?style=for-the-badge](https://img.shields.io/badge/Database-MongoDB-darkgreen?style=for-the-badge)" />
\</p>

---

## Overview

**CampusOps AI** is a campus operations platform concept designed to make campus life more organized, connected, and efficient.

From reporting campus issues to discovering services and tracking updates, the vision is to bring essential campus operations into one accessible platform.

This repository currently contains the CampusOps AI landing page alongside an existing web application and API originally built for the Anga local-work MVP. The existing application is being preserved while the CampusOps-specific product is developed.

## Key Highlights

- **Modern Landing Page** — Responsive CampusOps AI experience with smooth animations.
- **Web Application** — React-based application with authentication and file-based routing.
- **User Management** — Existing worker and customer profiles and account flows.
- **Job Management** — Job posting, applications, saved items, and notifications.
- **AI Assistant** — Existing assistant and matching logic for the local jobs domain.
- **Backend API** — Express API with MongoDB, authentication middleware, and request validation.
- **Mobile Foundation** — Capacitor Android project and mobile build configuration.

## Product Vision

CampusOps AI aims to bring the following experiences together:

| Feature              | Purpose                                     |
| -------------------- | ------------------------------------------- |
| Issue Reporting      | Help students report campus problems        |
| Campus Services      | Make essential services easier to discover  |
| Maintenance Tracking | Follow the progress of reported issues      |
| Campus Operations    | Improve coordination between campus teams   |
| AI Assistance        | Provide intelligent campus-related guidance |

*These are planned CampusOps capabilities, not claims that the current application already implements them.*

## Current Implementation

The existing application and backend still support the Anga local-work MVP.

| Area            | Currently Available                      | Future CampusOps Direction               |
| --------------- | ---------------------------------------- | ---------------------------------------- |
| Authentication  | Worker and Customer                      | Student, Staff, Admin, Operations Team   |
| AI Assistant    | Job and worker discovery                 | Campus operations guidance               |
| Backend         | Jobs, users, applications, notifications | Campus issues, facilities, rooms, events |
| User Experience | Worker and customer workflows            | Campus-specific experiences              |

**Development note:** Campus-specific issue reporting, facilities work orders, campus roles, room scheduling, event operations, and related APIs are still to be implemented. Homepage phone illustrations are concept mockups, not screenshots of a fully functioning CampusOps application.

For more details:

- [Project Overview](docs/project-overview.md)
- [Architecture Notes](docs/architecture.md)
- [API Documentation](docs/api-documentation.md)

## Technology Stack

**Frontend**

- React 19
- TypeScript
- TanStack Start, Router & Query
- Vite 8
- Tailwind CSS 4
- GSAP, ScrollTrigger & Lenis
- Lucide & Sonner

**Backend**

- Node.js
- Express 5
- MongoDB & Mongoose
- JWT Authentication
- Node.js Crypto

**Mobile**

- Capacitor 8
- Android Gradle Project

## Project Structure

```text
CampusOps-AI/
├── frontend/
│   ├── android/
│   ├── mobile/
│   ├── public/
│   └── src/
│       ├── assets/
│       ├── components/
│       ├── hooks/
│       ├── lib/
│       └── routes/
│
├── backend/
│   └── server/
│       ├── config/
│       ├── middleware/
│       ├── models/
│       ├── routes/
│       ├── utils/
│       ├── seed.js
│       └── server.js
│
├── docs/
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
└── bun.lock
```

The current backend uses route handlers for request logic. Separate controller and service layers have not been added.

## Getting Started

### Prerequisites

Make sure you have:

- Node.js 22.12 or later
- npm or Bun
- MongoDB for backend functionality
- Android Studio and Android SDK (only for Android builds)

### 1. Clone the Repository

```bash
git clone https://github.com/pranavvv-git/CampusOps-AI-Hackathon.git
cd CampusOps-AI-Hackathon
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

For Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Open `.env` and configure:

```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_private_secret
```

Keep your actual `.env` file private. Never commit database credentials or production secrets.

The Google Maps key is optional. If exposed through a `VITE_` variable, restrict it in Google Cloud.

### 4. Run the Frontend

```bash
npm run dev:web
```

Open:

[**http://localhost:8080/**](http://localhost:8080/)

The frontend can run independently, but API-backed features require the backend.

### 5. Run the Backend

Make sure MongoDB is running and your environment variables are configured.

```bash
npm run dev:api
```

The API runs on port `5000` by default.

Health endpoint:

```text
http://localhost:5000/api/health
```

### 6. Run the Complete Project

Once MongoDB and `.env` are configured:

```bash
npm run dev
```

This starts the frontend and backend together.

## Available Commands

| Command                | Description                |
| ---------------------- | -------------------------- |
| `npm run dev`          | Start frontend and backend |
| `npm run dev:web`      | Start frontend only        |
| `npm run dev:api`      | Start backend only         |
| `npm run build`        | Build frontend             |
| `npm run preview`      | Preview production build   |
| `npm run lint`         | Run frontend lint checks   |
| `npm run build:mobile` | Build mobile frontend      |
| `npm run android:sync` | Sync Android assets        |

## Verification

Run the available checks:

```bash
npm run build
npm run lint
```

The supplied backend does not currently have a dedicated test or lint script. Database-backed startup also requires a reachable MongoDB instance.

A successful frontend build does not independently verify backend or database functionality.

## Roadmap

- [x] Introduce campus-specific authentication and user roles.
- [x] Build campus issue reporting and tracking.
- [x] Develop facilities and maintenance workflows.
- [x] Add campus, room, and event management.
- [x] Connect AI assistance to campus-specific data.
- [x] Add production-ready notifications and OTP delivery.
- [x] Implement automated frontend and backend tests.

## Team

**Team Tech Force**

- Yash
- Aaditya
- Pranav Thakur

## License

No license was present in the supplied project, and no license has been selected yet. A suitable license should be chosen before distributing this repository as open-source software.

---

\<p align="center">
&#x20; \<strong>CampusOps AI\</strong>
&#x20; \<br />
&#x20; Building a smarter, more connected campus experience.
\</p>

