# Database

This page describes the database architecture used by **PCIRC Community Edition**.

---

# Overview

PCIRC Community Edition uses **SQLite** as its default database engine.

SQLite is lightweight, portable, serverless, and ideal for:

- Personal use
- Small organizations
- Testing
- Development
- Educational environments

Future releases may support:

- PostgreSQL
- MySQL / MariaDB
- Microsoft SQL Server

---

# Database Engine

| Property | Value |
|----------|-------|
| Database | SQLite |
| File | `pcirc.db` |
| ORM | SQLAlchemy |
| Default Encoding | UTF-8 |

---

# Database Location

Default location:

```
database/
└── pcirc.db
```

> The exact location may vary depending on your deployment.

---

# Database Architecture

```
Browser
      │
      ▼
Flask Application
      │
      ▼
SQLAlchemy ORM
      │
      ▼
SQLite Database
```

---

# Main Tables

## Users

Stores application user accounts.

Typical information:

- Username
- Password Hash
- Role
- Status
- Last Login

---

## Assets

Stores inventory records.

Typical information:

- Asset Name
- Category
- Brand
- Model
- Serial Number
- Location
- Purchase Date
- Warranty
- Status

---

## Categories

Stores asset categories.

Examples:

- Server
- Switch
- Router
- Firewall
- UPS
- Storage

---

## Photos

Stores uploaded asset photographs.

Each photo is associated with one asset.

---

## Audit History

Stores system audit records.

Examples:

- Asset Created
- Asset Updated
- User Created
- Password Changed

Audit records help maintain accountability.

---

## Login History

Stores user authentication activity.

Examples:

- Login Time
- Username
- Status
- Logout Time

---

# Relationships

```
Users
   │
   ├──────────────┐
   │              │
   ▼              ▼

Assets ------ Photos

   │
   ▼

Audit History

Users
   │
   ▼

Login History
```

---

# Data Integrity

PCIRC follows these principles:

- Unique usernames
- Unique serial numbers (recommended)
- Referential integrity
- Audit logging
- Password hashing
- Input validation

---

# Password Storage

Passwords are **never stored in plain text**.

PCIRC stores only secure password hashes.

---

# Backup

Before updating PCIRC, back up the database.

Example:

```
database/
└── pcirc.db
```

Regular backups are strongly recommended.

---

# Restore

To restore:

1. Stop the application.
2. Replace the existing database with the backup.
3. Restart PCIRC.
4. Verify the application.

---

# Performance

SQLite performs well for:

- Small organizations
- Departmental deployments
- Thousands of asset records

For larger deployments, consider migrating to PostgreSQL in future versions.

---

# Future Database Roadmap

## Community Edition

- SQLite

## Professional Edition

- SQLite
- PostgreSQL

## Enterprise Edition

- PostgreSQL
- High Availability
- Automated Backup
- Database Replication

---

# Security

Database security recommendations:

- Restrict file permissions.
- Encrypt backup archives.
- Keep backups off-site.
- Never expose the database directly to the Internet.
- Use HTTPS for all web access.
- Regularly review audit logs.

---

# Developer Notes

Developers should:

- Use SQLAlchemy ORM.
- Avoid direct SQL unless necessary.
- Use transactions for critical operations.
- Validate all user input.
- Maintain backward compatibility during schema updates.

---

# Related Documentation

- Installation
- Administrator Guide
- Backup & Restore
- Security
- Troubleshooting

---

## Copyright

Copyright © 2026 Hanafi Mohd Radi

PCIRC – Property & Configuration Inventory Resource Center