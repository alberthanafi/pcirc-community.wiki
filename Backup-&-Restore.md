# Backup & Restore

This guide explains how to safely back up and restore **PCIRC Community Edition**.

Regular backups help protect your inventory data from hardware failures, accidental deletion, software errors, or system upgrades.

---

# Overview

PCIRC stores its data primarily in:

- SQLite database
- Uploaded files (if enabled)
- Configuration files

A complete backup should include all of these components.

---

# What Should Be Backed Up?

Recommended items:

```
pcirc-community/
│
├── database/
│   └── pcirc.db
│
├── uploads/          (if available)
│
├── static/uploads/   (if used)
│
├── .env              (if used)
│
└── config files
```

The **database** is the most important file because it contains:

- User accounts
- Asset records
- Categories
- Warranty information
- Audit history
- Login history

---

# Backup Frequency

| Environment | Recommendation |
|-------------|----------------|
| Personal | Weekly |
| Small Office | Daily |
| Production | Daily + Off-site Backup |

---

# Manual Backup

## Windows

1. Stop PCIRC (recommended).
2. Navigate to the project folder.
3. Copy:

```
database/
└── pcirc.db
```

4. Paste the file into a secure backup location.

Example:

```
D:\Backups\PCIRC\
```

---

## Linux

```bash
cp database/pcirc.db ~/Backups/
```

---

# Full Project Backup

For maximum protection, copy the entire project directory.

Example:

```
pcirc-community/
```

Store the backup on:

- External Drive
- NAS
- Secure Cloud Storage

---

# Restore Database

Before restoring:

- Stop the application.
- Backup the current database.

Replace the database file:

```
database/
└── pcirc.db
```

with your backup copy.

Start PCIRC again.

---

# Verify Restoration

After restoring:

- Login successfully
- Check Dashboard
- Verify Assets
- Verify Users
- Verify Photos
- Verify Audit History

Ensure all expected data is present.

---

# Recommended Backup Schedule

## Daily

- Database

## Weekly

- Full Project

## Monthly

- Off-site Backup

---

# Version Compatibility

Restore databases only into compatible versions of PCIRC.

Example:

| Database Version | Compatible Application |
|------------------|------------------------|
| v1.4.x | v1.4.x |
| v1.5.x | v1.5.x |

If a database migration is required, follow the release notes before restoring.

---

# Before Updating PCIRC

Always:

- Backup the database.
- Backup uploaded files.
- Read the release notes.
- Verify the backup.
- Test the restore process if possible.

---

# Storage Recommendations

Keep backups in at least two locations.

Example:

- Local Computer
- External Drive
- NAS
- Secure Cloud Storage

Follow the **3-2-1 backup strategy** whenever possible:

- **3** copies of your data
- **2** different storage media
- **1** copy stored off-site

---

# Security

Backup files may contain sensitive information.

Protect backups by:

- Restricting file access
- Encrypting backup archives
- Storing backups securely
- Never publishing backup files

---

# Disaster Recovery

If the system becomes unavailable:

1. Stop PCIRC.
2. Restore the latest verified backup.
3. Restart the application.
4. Verify system functionality.
5. Review audit history for any inconsistencies.

---

# Troubleshooting

### Database cannot be restored

- Ensure the application is stopped.
- Verify file permissions.
- Confirm the backup file is not corrupted.

---

### Missing uploaded files

Restore the corresponding uploads directory in addition to the database.

---

### Login issues after restore

- Verify that the restored database matches the application version.
- Check whether the administrator account exists in the restored backup.

---

# Best Practices

- Automate backups where possible.
- Test restores regularly.
- Keep multiple generations of backups.
- Label backups with the date and version.
- Never overwrite your only backup.

Example:

```
pcirc_backup_2026-07-05_v1.4.0.db
```

---

# Future Enhancements

Future releases may include:

- One-click Backup
- One-click Restore
- Scheduled Automatic Backups
- Compressed Backup Archives
- Encrypted Backup Files
- Cloud Backup Integration
- Backup Verification

---

# Related Documentation

- Installation
- Administrator Guide
- Database
- Security
- Troubleshooting

---

## Copyright

Copyright © 2026 Hanafi Mohd Radi

PCIRC – Property & Configuration Inventory Resource Center