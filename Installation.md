# Installation

This guide explains how to install and run **PCIRC Community Edition** on Windows, Linux, and macOS.

---

# System Requirements

## Minimum Requirements

| Component | Requirement |
|-----------|-------------|
| CPU | Dual-Core 2.0 GHz |
| RAM | 4 GB |
| Storage | 500 MB free space |
| Operating System | Windows 10/11, Ubuntu 22.04+, Debian 12+, macOS |
| Python | 3.11 or newer |

---

# Recommended Requirements

| Component | Recommendation |
|-----------|----------------|
| CPU | Quad-Core |
| RAM | 8 GB or more |
| Storage | SSD |
| Python | Latest stable release |

---

# Prerequisites

Install the following software before continuing:

- Python 3.11 or newer
- Git
- pip (included with Python)

Verify your installation:

```bash
python --version
pip --version
git --version
```

---

# Clone the Repository

```bash
git clone https://github.com/alberthanafi/pcirc-community.git
```

Move into the project folder:

```bash
cd pcirc-community
```

---

# Create a Virtual Environment

Windows

```bash
python -m venv .venv

.venv\Scripts\activate
```

Linux/macOS

```bash
python3 -m venv .venv

source .venv/bin/activate
```

---

# Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Configure Environment

Copy the example environment file.

Windows

```cmd
copy .env.example .env
```

Linux/macOS

```bash
cp .env.example .env
```

Edit the `.env` file if required.

---

# Initialize Database

If using a fresh installation:

```bash
python init_db.py
```

If the project already contains a demo database, this step can be skipped.

---

# Start the Application

```bash
python app.py
```

Default address:

```
http://127.0.0.1:5000
```

---

# Default Demo Accounts

| Role | Username | Password |
|------|----------|----------|
| Administrator | admin | admin123 |
| ICT | ict | ict123 |
| Viewer | viewer | viewer123 |

> **Important:** Change the default administrator password before using PCIRC in a production environment.

---

# Updating PCIRC

Pull the latest changes:

```bash
git pull
```

Install any new dependencies:

```bash
pip install -r requirements.txt
```

Restart the application.

---

# Troubleshooting

### Python is not recognized

Ensure Python is installed and added to your system PATH.

---

### ModuleNotFoundError

Run:

```bash
pip install -r requirements.txt
```

---

### Database errors

Delete the demo database (if appropriate) and initialize it again:

```bash
python init_db.py
```

---

### Port already in use

Change the Flask port in your application configuration or stop the process currently using port 5000.

---

# Next Steps

After installation, continue with:

- Quick Start
- User Guide
- Administrator Guide