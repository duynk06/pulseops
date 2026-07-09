
# API Convention

## Base URL

```txt
/api/v1
Success Response
{
  "success": true,
  "message": "Request successful",
  "data": {}
}
Error Response
{
  "success": false,
  "message": "Something went wrong",
  "errorCode": "INTERNAL_SERVER_ERROR",
  "details": null
}
Pagination Response
{
  "success": true,
  "message": "Data fetched successfully",
  "data": {
    "items": [],
    "pagination": {
      "page": 1,
      "limit": 10,
      "totalItems": 100,
      "totalPages": 10
    }
  }
}
HTTP Status Codes
Status Code	Meaning
200	OK
201	Created
400	Bad Request
401	Unauthorized
403	Forbidden
404	Not Found
409	Conflict
422	Validation Error
500	Internal Server Error
Naming Convention
Endpoint Naming

Use plural nouns.

Good:
GET /api/v1/organizations
GET /api/v1/api-checks
GET /api/v1/incidents

Bad:
GET /api/v1/getOrganizations
GET /api/v1/checkApi
Query Parameters
?page=1&limit=10
?keyword=login
?status=active
?sortBy=createdAt&sortOrder=desc
Auth Header
Authorization: Bearer <access_token>
Main Endpoints
Auth
POST /api/v1/auth/register
POST /api/v1/auth/login
POST /api/v1/auth/refresh-token
POST /api/v1/auth/logout
GET  /api/v1/auth/me
Organizations
GET    /api/v1/organizations
POST   /api/v1/organizations
GET    /api/v1/organizations/:id
PATCH  /api/v1/organizations/:id
DELETE /api/v1/organizations/:id
API Checks
GET    /api/v1/organizations/:organizationId/api-checks
POST   /api/v1/organizations/:organizationId/api-checks
GET    /api/v1/api-checks/:id
PATCH  /api/v1/api-checks/:id
DELETE /api/v1/api-checks/:id
Monitoring Results
GET /api/v1/api-checks/:id/results
GET /api/v1/api-checks/:id/uptime
GET /api/v1/api-checks/:id/response-time
Incidents
GET   /api/v1/organizations/:organizationId/incidents
GET   /api/v1/incidents/:id
PATCH /api/v1/incidents/:id/status
Public Status
GET /api/v1/status/:slug