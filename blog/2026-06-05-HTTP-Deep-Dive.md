---
# HTTP Deep Dive: The Language of the Web
---


# HTTP Deep Dive: The Language of the Web

- HTTP - HyperText Transfer Protocol
- Communication protocol between Client < - > Server
Example: 
      Browser < - > Website
      Mobile App < - > Backend API
      AI Frontend < - > LLM Service

Sample:
GET /users/123 HTTP/1.1
Host: api.example.com
Authorization: Bearer TOKEN


Methods : GET, POST, PUT, PATCH, DELETE

Put: Replace data entirely
Patch: updates it

# Visual Summary
GET     → Read
POST    → Create
PUT     → Replace
PATCH   → Update
DELETE  → Remove


# Status Codes

1xx - Informational Rarely used directly.

2xx - Success
Common:
200 OK
201 Created
204 No Content

3xx - Redirection  Browser should go elsewhere.
Examples:
301 Moved Permanently
302 Found

4xx - Client Errors Client made a mistake.
Examples:
400 Bad Request
401 Unauthorized
403 Forbidden
404 Not Found
429 Too Many Requests

5xx - Server Errors Server failed.
Examples:
500 Internal Server Error
502 Bad Gateway
503 Service Unavailable

## Status Code Diagram
1xx → Information
2xx → Success
3xx → Redirect
4xx → Client Error
5xx → Server Error

## HTTP vs HTTPS
HTTP - Data sent in plain text
HTTPS - Encrypted communication

## Modern AI Architecture Example

User
 ↓
Next.js Frontend
 ↓
FastAPI Backend
 ↓
Vector Database
 ↓
LLM Provider
 ↓
Response

