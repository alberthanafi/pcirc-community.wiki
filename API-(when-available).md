# API

> **Status:** Planned for a future Community Edition release.

The REST API will enable external applications to securely integrate with **PCIRC (Property & Configuration Inventory Resource Center)**.

Future integrations may include:

- Mobile applications
- QR Code scanners
- Barcode scanners
- Asset management tools
- Monitoring systems
- Business intelligence platforms
- Third-party inventory systems

---

# API Goals

The API is intended to provide secure access to PCIRC resources while maintaining proper authentication and authorization.

Planned capabilities include:

- Asset Management
- User Management
- Categories
- Asset Photos
- Warranty Information
- Audit History
- Login History
- System Information

---

# Base URL

Development

```
http://localhost:5000/api/v1
```

Production

```
https://your-domain.example/api/v1
```

---

# API Versioning

PCIRC will use URL-based versioning.

Example:

```
/api/v1/
/api/v2/
```

This allows future API improvements while maintaining compatibility.

---

# Authentication

Planned authentication methods include:

- JSON Web Token (JWT)
- API Key (optional)
- OAuth 2.0 (future)
- OpenID Connect (future)

Example:

```
Authorization: Bearer <access_token>
```

---

# Planned Endpoints

## Authentication

| Method | Endpoint | Description |
|---------|----------|-------------|
| POST | `/auth/login` | Authenticate user |
| POST | `/auth/logout` | Logout current session |
| POST | `/auth/refresh` | Refresh access token |

---

## Assets

| Method | Endpoint |
|---------|----------|
| GET | `/assets` |
| GET | `/assets/{id}` |
| POST | `/assets` |
| PUT | `/assets/{id}` |
| DELETE | `/assets/{id}` |

---

## Categories

| Method | Endpoint |
|---------|----------|
| GET | `/categories` |
| POST | `/categories` |
| PUT | `/categories/{id}` |
| DELETE | `/categories/{id}` |

---

## Users

| Method | Endpoint |
|---------|----------|
| GET | `/users` |
| GET | `/users/{id}` |
| POST | `/users` |
| PUT | `/users/{id}` |
| DELETE | `/users/{id}` |

Access to these endpoints will be restricted according to user roles.

---

## Photos

| Method | Endpoint |
|---------|----------|
| GET | `/photos` |
| POST | `/photos/upload` |
| DELETE | `/photos/{id}` |

---

## Warranty

| Method | Endpoint |
|---------|----------|
| GET | `/warranty` |
| GET | `/warranty/expired` |
| GET | `/warranty/expiring` |

---

## Audit History

| Method | Endpoint |
|---------|----------|
| GET | `/audit` |

This endpoint will be accessible only to authorized users.

---

# Response Format

Successful responses will use JSON.

Example:

```json
{
  "success": true,
  "message": "Request completed successfully.",
  "data": []
}
```

Errors will also use JSON.

Example:

```json
{
  "success": false,
  "message": "Asset not found."
}
```

---

# HTTP Status Codes

| Code | Meaning |
|------|---------|
| 200 | OK |
| 201 | Created |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Validation Error |
| 500 | Internal Server Error |

---

# Security

The API is planned to include:

- HTTPS support
- JWT authentication
- Role-Based Access Control (RBAC)
- Input validation
- Rate limiting
- Secure password hashing
- Audit logging

---

# Documentation

When implemented, interactive API documentation may be available using:

- Swagger UI
- OpenAPI 3.x

Example:

```
/api/docs
```

---

# Roadmap

Planned API milestones:

### v1.5

- Read-only asset endpoints
- User authentication
- JWT authentication

### v1.6

- Full CRUD for assets
- Categories
- Warranty endpoints

### v2.0

- OpenAPI documentation
- API keys
- OAuth 2.0
- Webhooks
- Batch operations
- Multi-organization support

---

# Related Documentation

- Installation
- User Guide
- Administrator Guide
- Database
- Security
- Contributing

---

## Copyright

Copyright © 2026 Hanafi Mohd Radi

PCIRC – Property & Configuration Inventory Resource Center