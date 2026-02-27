# Project Plan: Task Management Web Application

## Overview

A modern, full-stack **Task Management Web Application** that allows users to create, organize, and track tasks and projects. The app supports team collaboration, real-time updates, and rich task metadata.

---

## 1. Project Requirements & Scope

### Core Features
- **User Authentication**: Register, login, logout, password reset
- **Task CRUD**: Create, read, update, delete tasks
- **Project Organization**: Group tasks into projects/boards
- **Task Properties**: Title, description, due date, priority, status, assignee, labels/tags
- **Filtering & Search**: Filter by status, priority, assignee, due date; full-text search
- **Dashboard**: Overview of tasks, upcoming deadlines, activity feed
- **Team Collaboration**: Invite members to projects, assign tasks
- **Notifications**: In-app notifications for assignments and due dates

### Out of Scope (v1)
- Mobile native apps
- Time tracking
- File attachments
- Third-party integrations (Slack, GitHub, etc.)

---

## 2. System Architecture

```mermaid
graph TD
    Client[React Frontend SPA] -->|HTTPS REST/WebSocket| API[Node.js Express API]
    API -->|ORM queries| DB[(PostgreSQL Database)]
    API -->|Cache/Sessions| Cache[(Redis)]
    API -->|Email| Mail[SMTP / SendGrid]
    Admin[Admin Panel] -->|HTTPS| API
```

### Technology Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Frontend | React + TypeScript | Component-based, strong ecosystem |
| Styling | Tailwind CSS | Utility-first, rapid development |
| State Management | Zustand + React Query | Lightweight, server-state friendly |
| Backend | Node.js + Express + TypeScript | Familiar, fast, JS full-stack |
| ORM | Prisma | Type-safe, great DX, migrations |
| Database | PostgreSQL | Relational, ACID, robust |
| Cache | Redis | Sessions, rate limiting, pub/sub |
| Auth | JWT + Refresh Tokens | Stateless, scalable |
| Real-time | Socket.io | WebSocket abstraction |
| Testing | Vitest + Playwright | Unit + E2E |
| Deployment | Docker + Docker Compose | Portable, reproducible |

---

## 3. Database Schema

```mermaid
erDiagram
    User {
        uuid id PK
        string email
        string passwordHash
        string name
        string avatarUrl
        datetime createdAt
        datetime updatedAt
    }
    Project {
        uuid id PK
        string name
        string description
        string color
        uuid ownerId FK
        datetime createdAt
        datetime updatedAt
    }
    ProjectMember {
        uuid projectId FK
        uuid userId FK
        enum role
        datetime joinedAt
    }
    Task {
        uuid id PK
        string title
        text description
        enum status
        enum priority
        datetime dueDate
        uuid projectId FK
        uuid creatorId FK
        uuid assigneeId FK
        int position
        datetime createdAt
        datetime updatedAt
    }
    Label {
        uuid id PK
        string name
        string color
        uuid projectId FK
    }
    TaskLabel {
        uuid taskId FK
        uuid labelId FK
    }
    Comment {
        uuid id PK
        text content
        uuid taskId FK
        uuid authorId FK
        datetime createdAt
    }
    Notification {
        uuid id PK
        string type
        string message
        bool read
        uuid userId FK
        uuid taskId FK
        datetime createdAt
    }

    User ||--o{ Project : owns
    User ||--o{ ProjectMember : joins
    Project ||--o{ ProjectMember : has
    Project ||--o{ Task : contains
    Project ||--o{ Label : defines
    User ||--o{ Task : creates
    User ||--o{ Task : assigned
    Task ||--o{ TaskLabel : tagged
    Label ||--o{ TaskLabel : applied
    Task ||--o{ Comment : has
    User ||--o{ Comment : writes
    User ||--o{ Notification : receives
```

### Enums
- **Task Status**: `TODO`, `IN_PROGRESS`, `IN_REVIEW`, `DONE`, `CANCELLED`
- **Task Priority**: `LOW`, `MEDIUM`, `HIGH`, `URGENT`
- **Project Member Role**: `OWNER`, `ADMIN`, `MEMBER`, `VIEWER`

---

## 4. API Endpoints

### Authentication
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login, returns JWT |
| POST | `/api/auth/logout` | Invalidate refresh token |
| POST | `/api/auth/refresh` | Refresh access token |
| POST | `/api/auth/forgot-password` | Send reset email |
| POST | `/api/auth/reset-password` | Reset with token |

### Users
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/users/me` | Get current user profile |
| PATCH | `/api/users/me` | Update profile |
| PATCH | `/api/users/me/password` | Change password |

### Projects
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/projects` | List user's projects |
| POST | `/api/projects` | Create project |
| GET | `/api/projects/:id` | Get project details |
| PATCH | `/api/projects/:id` | Update project |
| DELETE | `/api/projects/:id` | Delete project |
| GET | `/api/projects/:id/members` | List members |
| POST | `/api/projects/:id/members` | Invite member |
| DELETE | `/api/projects/:id/members/:userId` | Remove member |

### Tasks
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/projects/:id/tasks` | List tasks with filters |
| POST | `/api/projects/:id/tasks` | Create task |
| GET | `/api/tasks/:id` | Get task details |
| PATCH | `/api/tasks/:id` | Update task |
| DELETE | `/api/tasks/:id` | Delete task |
| PATCH | `/api/tasks/:id/position` | Reorder task |

### Comments & Notifications
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/tasks/:id/comments` | List comments |
| POST | `/api/tasks/:id/comments` | Add comment |
| DELETE | `/api/comments/:id` | Delete comment |
| GET | `/api/notifications` | List notifications |
| PATCH | `/api/notifications/:id/read` | Mark as read |
| PATCH | `/api/notifications/read-all` | Mark all as read |

---

## 5. Frontend Structure & UI/UX

### Pages / Routes
```
/                        → Landing page (unauthenticated)
/login                   → Login page
/register                → Register page
/forgot-password         → Password reset request
/app                     → App shell (authenticated)
/app/dashboard           → Dashboard overview
/app/projects            → Projects list
/app/projects/:id        → Project board view
/app/projects/:id/list   → Project list view
/app/tasks/:id           → Task detail modal/page
/app/settings            → User settings
/app/notifications       → Notifications center
```

### Key UI Components
- **Kanban Board**: Drag-and-drop columns by status
- **Task Card**: Compact view with priority badge, due date, assignee avatar
- **Task Detail Panel**: Slide-over panel with full task editing
- **Command Palette**: Quick task/project search (Cmd+K)
- **Notification Bell**: Real-time badge with dropdown
- **Project Sidebar**: Navigation with project list and quick actions

---

## 6. Authentication & Authorization Strategy

### Auth Flow
```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant DB as Database
    participant R as Redis

    C->>A: POST /auth/login credentials
    A->>DB: Verify user + password hash
    DB-->>A: User record
    A->>R: Store refresh token
    A-->>C: Access token 15min + Refresh token 7d httpOnly cookie
    C->>A: Request with Bearer access token
    A-->>C: Protected resource
    C->>A: POST /auth/refresh cookie
    A->>R: Validate refresh token
    A-->>C: New access token
```

### Authorization Rules
- **Project Owner**: Full control — edit, delete project, manage all members
- **Project Admin**: Manage members, edit/delete any task
- **Project Member**: Create/edit own tasks, comment on all tasks
- **Project Viewer**: Read-only access to project and tasks

---

## 7. Deployment & Infrastructure

### Docker Compose (Development)
```
services:
  - app (React dev server, port 3000)
  - api (Node.js, port 4000)
  - db (PostgreSQL, port 5432)
  - redis (Redis, port 6379)
  - mailhog (Local SMTP, port 8025)
```

### Production Deployment
- **Frontend**: Vercel or Netlify (static SPA)
- **Backend API**: Railway, Render, or AWS ECS
- **Database**: Managed PostgreSQL (Supabase, Railway, or AWS RDS)
- **Redis**: Upstash or Redis Cloud
- **CI/CD**: GitHub Actions — lint, test, build, deploy on merge to main

### Environment Variables
```
DATABASE_URL
REDIS_URL
JWT_SECRET
JWT_REFRESH_SECRET
SMTP_HOST / SMTP_PORT / SMTP_USER / SMTP_PASS
FRONTEND_URL
PORT
NODE_ENV
```

---

## 8. Project Folder Structure

```
/
├── frontend/
│   ├── src/
│   │   ├── components/       # Reusable UI components
│   │   ├── pages/            # Route-level page components
│   │   ├── hooks/            # Custom React hooks
│   │   ├── stores/           # Zustand state stores
│   │   ├── api/              # React Query hooks + API client
│   │   ├── types/            # TypeScript interfaces
│   │   └── utils/            # Helper functions
│   ├── public/
│   ├── index.html
│   ├── vite.config.ts
│   └── package.json
│
├── backend/
│   ├── src/
│   │   ├── routes/           # Express route handlers
│   │   ├── controllers/      # Business logic
│   │   ├── middleware/       # Auth, validation, error handling
│   │   ├── services/         # External services (email, etc.)
│   │   ├── prisma/           # Schema + migrations
│   │   ├── types/            # TypeScript types
│   │   └── utils/            # Helpers
│   ├── tests/
│   ├── prisma/
│   │   └── schema.prisma
│   └── package.json
│
├── docker-compose.yml
├── docker-compose.prod.yml
└── README.md
```

---

## 9. Implementation Phases

### Phase 1 — Foundation
- [ ] Initialize monorepo with frontend (Vite + React) and backend (Express)
- [ ] Set up Docker Compose with PostgreSQL and Redis
- [ ] Configure Prisma with initial schema and migrations
- [ ] Implement auth endpoints (register, login, refresh, logout)
- [ ] Build login/register UI pages

### Phase 2 — Core Features
- [ ] Projects CRUD (API + UI)
- [ ] Tasks CRUD with Kanban board view
- [ ] Task detail panel with all fields
- [ ] Labels and filtering

### Phase 3 — Collaboration
- [ ] Project member invitations
- [ ] Task assignment
- [ ] Comments on tasks
- [ ] Real-time updates via Socket.io

### Phase 4 — Polish
- [ ] Notifications system
- [ ] Dashboard with activity feed
- [ ] Command palette search
- [ ] Drag-and-drop task reordering

### Phase 5 — Production Readiness
- [ ] Unit and integration tests
- [ ] E2E tests with Playwright
- [ ] CI/CD pipeline with GitHub Actions
- [ ] Production deployment configuration
- [ ] README and documentation

---

## Summary

This plan covers a production-quality Task Management application with a clear separation of concerns, scalable architecture, and a phased implementation approach. The technology choices favor developer experience and type safety throughout the stack.
