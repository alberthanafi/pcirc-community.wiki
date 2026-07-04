# Troubleshooting

This page provides solutions to common issues encountered while installing, running, and maintaining **PCIRC Community Edition**.

If your issue is not listed here, please search the project's GitHub Issues or create a new Issue with detailed information.

---

# Before You Start

Before troubleshooting, verify the following:

- You are using a supported version of Python.
- All required dependencies are installed.
- The virtual environment is activated.
- The database exists.
- The application configuration is correct.

---

# Application Will Not Start

## Symptoms

- Flask exits immediately
- Application does not launch
- Terminal returns an error

## Possible Causes

- Missing dependencies
- Incorrect Python version
- Invalid configuration

## Solution

Install required packages:

```bash
pip install -r requirements.txt
```

Verify Python version:

```bash
python --version
```

---

# ModuleNotFoundError

## Symptoms

```
ModuleNotFoundError: No module named 'xxxxx'
```

## Solution

Install missing dependencies:

```bash
pip install -r requirements.txt
```

If the problem persists:

```bash
pip install package_name
```

---

# Database Not Found

## Symptoms

```
sqlite3.OperationalError
unable to open database file
```

## Solution

- Verify that `pcirc.db` exists.
- Confirm the database path is correct.
- Check file permissions.
- Initialize a new database if required.

---

# Database Locked

## Symptoms

```
database is locked
```

## Possible Causes

- Multiple applications accessing SQLite simultaneously.
- Another process is holding the database file.

## Solution

- Close other applications using the database.
- Restart PCIRC.
- Restart the operating system if necessary.

---

# Login Failed

## Symptoms

- Invalid username or password.
- Unable to access the dashboard.

## Solution

Verify:

- Username
- Password
- Account status

For demo installations:

| Username | Password |
|-----------|----------|
| admin | admin123 |

If passwords have been changed, use an administrator account to reset them.

---

# Permission Denied

## Symptoms

User cannot:

- Create assets
- Edit assets
- Delete records

## Solution

Verify the user's assigned role.

| Role | Access |
|------|---------|
| Administrator | Full |
| ICT | Operational |
| Viewer | Read Only |

---

# Uploaded Images Not Displaying

## Symptoms

- Broken image icon
- Missing asset photos

## Solution

Check:

- Upload directory exists.
- File permissions.
- Image file format.
- File size limits.

Supported formats:

- JPG
- JPEG
- PNG
- WEBP

---

# CSS or JavaScript Not Loading

## Symptoms

- Broken page layout
- Missing styling
- Buttons not working

## Solution

- Refresh the browser.
- Clear browser cache.
- Verify the `static/` directory exists.
- Check browser Developer Tools for missing files.

---

# Page Not Found (404)

## Symptoms

```
404 Not Found
```

## Solution

Verify:

- Correct URL
- Application is running
- Route exists
- No typing mistakes

---

# Internal Server Error (500)

## Symptoms

```
500 Internal Server Error
```

## Solution

Review the application console or log output for the full error message.

Common causes include:

- Database errors
- Missing configuration
- Unexpected exceptions

---

# Port Already in Use

## Symptoms

```
Address already in use
```

## Solution

Stop the process using the port or change the application's port configuration.

---

# Slow Performance

## Possible Causes

- Large database
- Slow storage device
- Low available memory
- Too many simultaneous users

## Recommendations

- Use an SSD.
- Close unnecessary applications.
- Archive old data.
- Upgrade hardware if needed.

---

# Backup Cannot Be Restored

## Solution

Verify:

- Backup file is not corrupted.
- Backup matches the application version.
- Database file permissions are correct.

Always test backups before relying on them.

---

# Browser Cache Issues

Sometimes old files remain cached.

Try:

- Hard Refresh

Windows

```
Ctrl + F5
```

macOS

```
Cmd + Shift + R
```

---

# Virtual Environment Problems

Activate the virtual environment.

Windows

```bash
.venv\Scripts\activate
```

Linux/macOS

```bash
source .venv/bin/activate
```

---

# Dependency Problems

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

Reinstall dependencies:

```bash
pip install -r requirements.txt
```

---

# SQLite Version Issues

Check SQLite version:

```bash
python
```

```python
import sqlite3
print(sqlite3.sqlite_version)
```

---

# Reporting a Bug

If you believe you have found a bug:

1. Confirm the issue can be reproduced.
2. Search existing GitHub Issues.
3. If no matching issue exists, create a new one.

Please include:

- PCIRC version
- Operating System
- Python version
- Browser
- Steps to reproduce
- Expected behavior
- Actual behavior
- Screenshots (if applicable)
- Error messages

---

# Frequently Asked Questions

### Does PCIRC support PostgreSQL?

Not in the current Community Edition.

---

### Can multiple users use PCIRC simultaneously?

Yes, within the practical limitations of SQLite.

---

### Is Docker supported?

Refer to the latest release documentation for current support.

---

### Can I use PCIRC commercially?

Please refer to the project's LICENSE file.

---

# Still Need Help?

Visit the project repository:

https://github.com/alberthanafi/pcirc-community

If your issue is not documented:

- Search existing Issues.
- Open a new Issue.
- Include as much detail as possible.

---

# Related Documentation

- Installation
- Quick Start
- User Guide
- Administrator Guide
- Database
- Security
- Backup & Restore

---

## Copyright

Copyright © 2026 Hanafi Mohd Radi

PCIRC – Property & Configuration Inventory Resource Center