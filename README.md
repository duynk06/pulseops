# PulseOps

PulseOps is a Synthetic API Monitoring Platform that helps developers monitor deployed APIs, track uptime, measure response time, detect failures, generate incidents, and publish public status pages.

## Overview

Modern applications often rely on multiple APIs and services. After deployment, developers need to know whether their services are still running correctly, responding within an acceptable time, and meeting expected response conditions.

PulseOps solves this problem by allowing users to create scheduled API checks with assertions such as:

- Expected HTTP status code
- Maximum response time
- Response body contains specific values
- Service availability
- Failure detection
- Incident generation
- Public status page updates

## Core Features

- User authentication and authorization
- Organization and team management
- API check management
- Scheduled API monitoring
- Status code assertion
- Response time assertion
- Response body assertion
- Monitoring history
- Incident lifecycle management
- Public status page
- Dashboard and reports
- Dockerized development environment

## Tech Stack

### Frontend

- React
- TypeScript
- TailwindCSS
- React Router DOM
- TanStack React Query
- Redux Toolkit
- Axios

### Backend API

- Node.js
- Express.js
- TypeScript
- SQL Server
- JWT Authentication

### Worker Service

- Node.js
- TypeScript
- Scheduled jobs
- HTTP client
- Monitoring engine

### DevOps

- Docker
- Docker Compose
- GitHub Actions

## Project Structure

```txt
pulseops/
├── client/              # React TypeScript frontend
├── api-server/          # Express.js REST API server
├── worker/              # Background monitoring worker
├── docs/                # Project documentation
├── .github/             # GitHub workflows and templates
├── README.md
├── CHANGELOG.md
├── .env.example
└── docker-compose.yml
Main Modules
Authentication
Register
Login
Refresh token
Logout
Get current user
API Checks
Create API check
Update API check
Delete API check
Enable / disable API check
Configure method, URL, headers, body, timeout, interval
Assertions
Expected status code
Response time limit
Response body contains value
Monitoring
Scheduled checks
Response time tracking
Success / failure result
Error reason logging
Uptime calculation
Incidents
Auto-create incident when a check fails
Update incident status
Resolve incident when service recovers
View incident history
Status Page
Public service status
Current service health
Incident history
Uptime summary
Local Development

Coming soon.

Environment Variables

See .env.example.

Git Workflow

See docs/GIT_CONVENTION.md.

Roadmap

See docs/ROADMAP.md.

License

This project is for learning and portfolio purposes.