# Administrator Guide

Welcome to the **PCIRC Community Edition Administrator Guide**.

This guide explains how to manage, secure, and maintain a PCIRC deployment.

---

# Overview

The Administrator is responsible for:

- Managing user accounts
- Managing system assets
- Maintaining database integrity
- Performing backups
- Monitoring audit history
- Ensuring system security

---

# Administrator Responsibilities

Typical responsibilities include:

- Create and manage user accounts
- Configure user permissions
- Manage inventory records
- Review audit logs
- Maintain database backups
- Monitor warranty information
- Keep the application updated

---

# Administrator Login

Login using an Administrator account.

Example:

```
Username: admin
Password: ********
```

After logging in, Administrator-only functions become available.

---

# Dashboard

The Administrator Dashboard provides an overview of:

- Total Assets
- Active Users
- Warranty Status
- Recent Activities
- Audit Events

Use this information to monitor the health of the inventory system.

---

# User Management

Navigate to:

```
Administration → Users
```

Administrators can:

- Create users
- Edit users
- Disable users
- Reset passwords
- Assign roles

---

# User Roles

## Administrator

Full access to the system.

Permissions include:

- User Management
- Asset Management
- Photo Management
- Audit History
- Login History
- System Configuration

---

## ICT

Operational role.

Permissions include:

- View Assets
- Add Assets
- Edit Assets
- Upload Photos

Restrictions:

- Cannot manage users
- Cannot modify system configuration

---

## Viewer

Read-only role.

Permissions include:

- View Dashboard
- Search Assets
- View Asset Details

Restrictions:

- Cannot create
- Cannot edit
- Cannot delete

---

# Password Management

Administrators should:

- Require strong passwords
- Reset compromised passwords immediately
- Disable inactive accounts
- Remove unused accounts

Recommended password policy:

- Minimum 12 characters
- Uppercase letters
- Lowercase letters
- Numbers
- Special characters

Example:

```
Pcirc@2026Secure!
```

---

# Asset Administration

Administrators may:

- Register new assets
- Edit existing assets
- Delete obsolete assets
- Update warranty information
- Change asset locations
- Upload documentation

Always verify:

- Serial Number
- Asset Name
- Category
- Warranty Dates

before saving.

---

# Photo Management

Recommended practices:

- Use clear photographs
- Avoid blurry images
- Remove confidential information from photos
- Compress large images before uploading

Supported formats:

- JPG
- JPEG
- PNG
- WEBP

---

# Audit History

The Audit History records important actions, including:

- User Login
- Asset Creation
- Asset Updates
- Asset Deletion
- User Changes

Administrators should review audit logs regularly to detect:

- Unauthorized access
- Unexpected changes
- Suspicious activities

---

# Login History

Review login records to identify:

- Failed login attempts
- Unusual login times
- Unknown IP addresses (if enabled)
- Repeated authentication failures

Investigate abnormal activity promptly.

---

# Backup Procedures

Regular backups are strongly recommended.

Suggested schedule:

| Frequency | Recommendation |
|------------|----------------|
| Daily | Database Backup |
| Weekly | Full Project Backup |
| Monthly | Off-site Backup |

Always verify backups before relying on them.

---

# Restore Procedures

Before restoring:

- Stop the application
- Backup the current database
- Replace the database with the backup copy
- Restart PCIRC
- Verify system functionality

---

# Software Updates

Before updating:

1. Backup the database.
2. Backup uploaded files.
3. Review the release notes.
4. Test the update in a non-production environment if possible.
5. Apply the update.
6. Verify system functionality.

---

# Security Recommendations

Administrators should:

- Change default passwords
- Restrict administrator accounts
- Keep Python packages updated
- Keep the operating system updated
- Enable HTTPS in production
- Restrict database access
- Perform regular backups
- Review audit logs frequently

---

# Maintenance Checklist

Daily

- Review Dashboard
- Check failed logins
- Verify backups

Weekly

- Review audit history
- Remove inactive users
- Update inventory

Monthly

- Update dependencies
- Review security settings
- Test database restore
- Archive old backups

---

# Disaster Recovery

If a failure occurs:

1. Stop the application.
2. Restore the latest verified backup.
3. Restart the application.
4. Verify data integrity.
5. Review audit history.
6. Document the incident.

---

# Troubleshooting

Common issues include:

### Users cannot log in

- Verify account status
- Reset password if required

---

### Database locked

- Ensure only one process is writing to SQLite
- Restart the application

---

### Images not uploading

- Check file permissions
- Verify supported image formats

---

### Backup failed

- Verify disk space
- Verify write permissions
- Retry the backup process

---

# Best Practices

- Follow the Principle of Least Privilege.
- Grant Administrator access only when necessary.
- Keep backups in multiple locations.
- Review logs regularly.
- Remove unused accounts promptly.
- Keep software dependencies updated.
- Test backups by performing periodic restore drills.

---

# Related Documentation

- Installation
- Quick Start
- User Guide
- Security
- Backup & Restore
- Troubleshooting

---

## Copyright

Copyright © 2026 Hanafi Mohd Radi

PCIRC – Property & Configuration Inventory Resource Center