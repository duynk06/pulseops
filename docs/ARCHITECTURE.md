# Architecture

## System Overview

PulseOps is designed as a multi-service application.

```txt
+------------------+
| React Frontend   |
| client           |
+--------+---------+
         |
         | HTTP REST API
         |
+--------v---------+
| API Server       |
| Node.js Express  |
+--------+---------+
         |
         | SQL Queries
         |
+--------v---------+
| SQL Server       |
| Main Database    |
+------------------+

+------------------+
| Worker Service   |
| Node.js          |
+--------+---------+
         |
         | Reads active checks
         | Executes HTTP requests
         | Stores results
         |
+--------v---------+
| SQL Server       |
+------------------+
Components
Client

The client is responsible for:

Rendering the dashboard
Handling authentication UI
Managing API checks
Showing monitoring results
Showing incidents
Displaying public status pages
API Server

The API server is responsible for:

Authentication
Authorization
Organization management
API check management
Incident management
Status page APIs
Dashboard APIs
Worker Service

The worker service is responsible for:

Loading active API checks
Running scheduled HTTP requests
Measuring response time
Validating assertions
Storing monitoring results
Creating incidents when checks fail
Resolving incidents when checks recover
Database

The database stores:

Users
Organizations
API checks
Monitoring results
Incidents
Status pages
Refresh tokens
Design Principles
Separate frontend, API server, and worker responsibilities
Keep business logic out of controllers
Use consistent API response format
Use environment variables for configuration
Avoid hard-coded secrets
Keep documentation updated
Use Docker for consistent local development