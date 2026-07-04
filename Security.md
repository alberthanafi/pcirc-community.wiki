# Security

This page describes the security features, recommendations, and best practices for **PCIRC Community Edition**.

---

# Security Overview

PCIRC is designed with security as a core principle.

The project follows common web application security practices to help protect:

- User Accounts
- Asset Information
- Uploaded Files
- Authentication Data
- Audit Records
- Configuration Data

---

# Authentication

PCIRC authenticates users before allowing access to protected resources.

Features include:

- Username & Password authentication
- Password hashing
- Role-Based Access Control (RBAC)
- Session management

Passwords are **never stored in plain text**.

---

# Role-Based Access Control (RBAC)

PCIRC uses three primary roles.

| Role | Permissions |
|------|-------------|
| Administrator | Full system access |
| ICT | Manage assets and photos |
| Viewer | Read-only access |

Always assign the **lowest level of privilege** required.

---

# Password Security

Administrators should enforce strong passwords.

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

Do **not** reuse passwords from other services.

---

# Session Security

To reduce unauthorized access:

- Log out after completing your work.
- Do not share administrator accounts.
- Avoid using shared accounts.
- Close the browser when using public computers.

Future releases may include:

- Automatic session timeout
- Multi-factor authentication (MFA)
- Account lockout after repeated failed logins

---

# Audit Logging

PCIRC records important system activities.

Examples include:

- User login
- Asset creation
- Asset updates
- Asset deletion
- User management actions

Administrators should review audit logs regularly.

---

# File Upload Security

When uploading files:

- Accept only supported image formats.
- Reject executable files.
- Validate uploaded file types.
- Limit upload size.
- Store uploaded files outside publicly writable locations when possible.

Never upload:

- Executable programs
- Scripts
- Unknown file types

---

# Database Security

Protect the database by:

- Restricting file permissions
- Backing up regularly
- Encrypting backup archives
- Preventing direct public access
- Keeping the operating system updated

---

# Backup Security

Recommended backup practices:

- Daily database backups
- Weekly full project backups
- Monthly off-site backups

Store backups securely and verify they can be restored.

---

# HTTPS

For production deployments, always use HTTPS.

Benefits include:

- Encrypted communication
- Protection against eavesdropping
- Improved user trust

Using a reverse proxy such as **Nginx** or **Apache** with TLS certificates is recommended.

---

# Dependency Management

Keep all dependencies up to date.

Regularly run:

```bash
pip install --upgrade -r requirements.txt
```

Review dependency changes before deploying updates.

---

# Server Security

Recommended practices:

- Keep the operating system updated.
- Enable a firewall.
- Disable unused services.
- Restrict administrator access.
- Monitor system logs.
- Use strong administrator passwords.

---

# Production Deployment Checklist

Before deploying PCIRC:

- Change default passwords
- Enable HTTPS
- Backup the database
- Restrict administrator accounts
- Verify file permissions
- Remove unused accounts
- Review audit logs
- Test backup restoration

---

# Security Reporting

If you discover a security vulnerability in PCIRC:

1. Do **not** publish the vulnerability publicly before it has been addressed.
2. Open a **private security report** if the repository enables GitHub Security Advisories.
3. If private reporting is unavailable, contact the project maintainer with enough information to reproduce the issue.

Please include:

- A description of the vulnerability
- Steps to reproduce
- Affected version(s)
- Potential impact
- Suggested mitigation (if known)

Responsible disclosure helps protect all users.

---

# Known Security Limitations

Community Edition is intended for:

- Learning
- Development
- Small organizations
- Personal projects

Before using PCIRC in a production environment, perform a security review appropriate for your organization.

---

# Security Roadmap

Future improvements may include:

- Multi-Factor Authentication (MFA)
- OAuth 2.0 / OpenID Connect
- LDAP / Active Directory integration
- Security event notifications
- API authentication tokens
- Login rate limiting
- Automatic session expiration
- Database encryption options

---

# Security Best Practices

- Use unique passwords.
- Keep software updated.
- Back up your database regularly.
- Review audit logs frequently.
- Grant Administrator access only when necessary.
- Remove inactive user accounts.
- Protect backup files.
- Keep the operating system patched.

---

# Related Documentation

- Installation
- Administrator Guide
- Database
- Backup & Restore
- Troubleshooting

---

## Copyright

Copyright © 2026 Hanafi Mohd Radi

PCIRC – Property & Configuration Inventory Resource Center