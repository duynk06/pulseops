# Roadmap

## Sprint 0 — Project Setup

### Goal

Initialize the project structure, Git workflow, documentation, and development environment.

### Tasks

- Create GitHub repository
- Create monorepo structure
- Add documentation files
- Add `.gitignore`
- Add `.env.example`
- Add README
- Define Git workflow
- Define API response convention
- Prepare Docker Compose structure

### Deliverables

- Repository initialized
- Documentation available
- Initial commit pushed to GitHub

---

## Sprint 1 — Frontend Foundation

### Goal

Set up the React TypeScript frontend application.

### Tasks

- Create React TypeScript project
- Install TailwindCSS
- Install React Router DOM
- Install Axios
- Install TanStack React Query
- Install Redux Toolkit
- Create base layout
- Create routing structure
- Create reusable UI components

### Deliverables

- Frontend app runs locally
- Base layout completed
- Initial pages created

---

## Sprint 2 — Backend Foundation

### Goal

Set up the Express.js backend API.

### Tasks

- Create Node.js TypeScript API server
- Configure Express
- Configure CORS
- Configure dotenv
- Create folder structure
- Create health check endpoint
- Create global error handler
- Create API response format

### Deliverables

- Backend server runs locally
- Health endpoint works
- Error handler works

---

## Sprint 3 — Authentication

### Goal

Implement user authentication.

### Tasks

- Create users table
- Register API
- Login API
- JWT access token
- Refresh token
- Auth middleware
- Protected route on frontend
- Store auth state

### Deliverables

- User can register
- User can login
- Protected APIs require token

---

## Sprint 4 — Organization Management

### Goal

Allow users to manage organizations.

### Tasks

- Create organizations table
- Create organization members table
- Create organization APIs
- Add role system
- Build organization UI

### Deliverables

- User can create organization
- User can view organizations
- User can manage members

---

## Sprint 5 — API Check Management

### Goal

Allow users to create and manage API checks.

### Tasks

- Create api_checks table
- Create API check CRUD
- Support method, URL, headers, body, timeout, interval
- Support enable / disable check
- Build API check UI

### Deliverables

- User can create API checks
- User can update API checks
- User can disable API checks

---

## Sprint 6 — Monitoring Worker

### Goal

Implement background scheduled monitoring.

### Tasks

- Create worker service
- Fetch active API checks
- Execute HTTP requests
- Measure response time
- Validate expected status code
- Store monitoring results
- Handle timeout and network errors

### Deliverables

- Worker runs scheduled checks
- Results are stored
- Failed checks are detected

---

## Sprint 7 — Incidents

### Goal

Automatically create and manage incidents.

### Tasks

- Create incidents table
- Auto-create incident when check fails
- Auto-resolve incident when check recovers
- Create incident APIs
- Build incident UI

### Deliverables

- Failed checks create incidents
- Incidents can be viewed
- Incidents can be resolved

---

## Sprint 8 — Public Status Page

### Goal

Provide a public page showing service status.

### Tasks

- Create status_pages table
- Create public status API
- Create public status page UI
- Show service status
- Show incident history

### Deliverables

- Public status page works
- Users can share service status link

---

## Sprint 9 — Dashboard and Reports

### Goal

Provide monitoring insights.

### Tasks

- Calculate uptime percentage
- Show response time chart
- Show recent failures
- Show incident count
- Show service summary cards

### Deliverables

- Dashboard displays monitoring data
- User can understand service health quickly

---

## Sprint 10 — Docker and Deployment

### Goal

Prepare the project for deployment.

### Tasks

- Add Dockerfile for client
- Add Dockerfile for API server
- Add Dockerfile for worker
- Add Docker Compose
- Add production environment variables
- Add GitHub Actions CI
- Write deployment guide

### Deliverables

- Project runs with Docker Compose
- CI pipeline works
- Deployment documentation completed