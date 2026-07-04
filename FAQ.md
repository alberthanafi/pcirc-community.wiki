# Frequently Asked Questions (FAQ)

This page answers common questions about **PCIRC (Property & Configuration Inventory Resource Center)**.

---

# General

## What is PCIRC?

PCIRC (Property & Configuration Inventory Resource Center) is an open-source web application designed to help organizations manage IT assets, configuration records, warranties, users, and audit history through a centralized interface.

---

## Who is PCIRC for?

PCIRC is suitable for:

- IT Departments
- Small and Medium Businesses
- Educational Institutions
- Students
- Home Labs
- Developers
- Open Source Enthusiasts

---

## Is PCIRC free?

Yes.

PCIRC Community Edition is open source and licensed under the MIT License.

---

## Is PCIRC production-ready?

The Community Edition is intended for:

- Learning
- Development
- Small organizations
- Internal deployments

Organizations should perform appropriate testing and security reviews before deploying it in production.

---

# Installation

## Which operating systems are supported?

PCIRC can run on:

- Windows 10/11
- Ubuntu
- Debian
- Fedora
- Other Linux distributions
- macOS

---

## Which Python version is required?

Python **3.11 or later** is recommended.

---

## Which database does PCIRC use?

The Community Edition uses **SQLite** by default.

Future editions may support PostgreSQL and other database systems.

---

## Does PCIRC require an Internet connection?

No.

PCIRC can operate entirely within a local network after installation.

---

# Features

## What can PCIRC manage?

PCIRC can manage:

- IT Assets
- Equipment Inventory
- Configuration Records
- Asset Photos
- Warranty Information
- User Accounts
- Audit History

---

## Can I upload asset photos?

Yes.

Supported formats include:

- JPG
- JPEG
- PNG
- WEBP

---

## Can multiple users use PCIRC simultaneously?

Yes.

SQLite supports multiple users for typical Community Edition workloads, although write operations are serialized.

---

## Does PCIRC support mobile devices?

Yes.

The interface is designed to be responsive and works with modern mobile browsers.

---

## Does PCIRC support barcode scanning?

Not currently.

Barcode and QR code support are planned for future releases.

---

## Does PCIRC support QR codes?

Not yet.

QR code functionality is planned for a future release.

---

# User Accounts

## What user roles are available?

PCIRC currently supports:

- Administrator
- ICT
- Viewer

Each role has different permissions.

---

## Can I create additional roles?

Not in the current Community Edition.

Future versions may support customizable roles and permissions.

---

## How do I reset a password?

An Administrator can reset user passwords through the User Management module.

---

# Security

## Are passwords stored securely?

Yes.

Passwords should be stored as secure hashes and are never intended to be stored in plain text.

---

## Does PCIRC support HTTPS?

Yes.

HTTPS should be configured using a reverse proxy such as Nginx or Apache in production deployments.

---

## Does PCIRC support Multi-Factor Authentication (MFA)?

Not currently.

MFA is planned for a future release.

---

# Backup

## How do I back up my data?

Back up the SQLite database file and any uploaded files.

Refer to the **Backup & Restore** guide for details.

---

## Can I restore an old backup?

Yes, provided it is compatible with your version of PCIRC.

Always verify backups before relying on them.

---

# API

## Does PCIRC provide a REST API?

Not yet.

REST API support is planned for future releases.

---

## Will Swagger/OpenAPI be supported?

Yes.

Interactive API documentation is planned for a future version.

---

# Development

## Can I contribute?

Absolutely.

Bug reports, documentation improvements, feature requests, testing, and code contributions are all welcome.

Please read the **Contributing** guide before submitting changes.

---

## Where can I report bugs?

Please use the GitHub **Issues** section for bug reports and feature requests.

Include:

- PCIRC version
- Operating System
- Python version
- Browser
- Steps to reproduce
- Error messages

---

## Is Docker supported?

Docker support is planned for a future release.

Check the latest release notes for current status.

---

# Future Plans

## Will PostgreSQL be supported?

Yes.

PostgreSQL support is planned for future editions.

---

## Will Active Directory or LDAP be supported?

This is planned for future Professional or Enterprise editions.

---

## Will PCIRC support multiple organizations?

Multi-organization support is planned for future major releases.

---

## Will there be a mobile application?

A dedicated mobile application is under consideration for a future release.

---

# Licensing

## Can I use PCIRC commercially?

Please review the LICENSE file included with the repository.

The Community Edition is licensed under the MIT License.

---

## May I modify the source code?

Yes.

The MIT License permits modification and redistribution, subject to the license terms.

---

# Support

## Where can I find documentation?

Documentation is available in the GitHub Wiki.

---

## How can I stay informed about new releases?

Follow the GitHub repository and review the Releases page for updates.

---

# Didn't Find Your Answer?

If your question is not answered here:

1. Search the GitHub Issues.
2. Review the Wiki.
3. Open a new Issue with detailed information.

We appreciate your feedback and contributions.

---

## Related Documentation

- Installation
- Quick Start
- User Guide
- Administrator Guide
- Database
- Security
- Backup & Restore
- API
- Contributing

---

## Copyright

Copyright © 2026 Hanafi Mohd Radi

PCIRC – Property & Configuration Inventory Resource Center