# Quick Start

This guide helps you get **PCIRC Community Edition** running in just a few minutes.

---

# Before You Begin

Make sure you have completed the **Installation** guide.

Requirements:

- PCIRC installed
- Python dependencies installed
- Database initialized
- Virtual environment activated (recommended)

---

# Start PCIRC

Navigate to the project directory:

```bash
cd pcirc-community
```

Start the application:

```bash
python app.py
```

If the application starts successfully, you should see output similar to:

```text
* Running on http://127.0.0.1:5000
```

Open your web browser and visit:

```
http://127.0.0.1:5000
```

---

# Sign In

Use one of the demo accounts:

| Role | Username | Password |
|------|----------|----------|
| Administrator | admin | admin123 |
| ICT | ict | ict123 |
| Viewer | viewer | viewer123 |

> **Security Notice:** These are demo accounts intended for testing. Change the default administrator password before using PCIRC in a production environment.

---

# Create Your First Asset

1. Log in as **Administrator**.
2. Open **Asset Management**.
3. Click **Add Asset**.
4. Enter the required information:
   - Asset Name
   - Category
   - Brand
   - Model
   - Serial Number
   - Location
   - Purchase Date
   - Warranty Information
5. Click **Save**.

Your first asset is now stored in the inventory.

---

# Upload an Asset Photo

1. Open the asset details.
2. Select **Photo Management**.
3. Click **Upload Photo**.
4. Choose an image file.
5. Save your changes.

The uploaded image will be associated with the asset.

---

# Create a User

1. Navigate to **User Management**.
2. Click **Add User**.
3. Enter:
   - Full Name
   - Username
   - Password
   - Role
4. Click **Save**.

Available roles include:

- Administrator
- ICT
- Viewer

---

# View Dashboard

The Dashboard provides a quick overview of your inventory.

Typical information includes:

- Total Assets
- Asset Categories
- Warranty Status
- Recently Added Assets
- Recent Activity

---

# Search Assets

Use the search bar to quickly locate assets by:

- Asset Name
- Serial Number
- Category
- Brand
- Model
- Location

Filtering options are available to narrow search results.

---

# View Audit History

Administrators can review system activity by navigating to:

**History → Audit History**

Audit logs help track important actions such as:

- Asset creation
- Asset updates
- User management
- Login activity

---

# Backup Your Database

Before making major changes, back up the database file.

Example:

```
database/
└── pcirc.db
```

Copy the database file to a secure backup location.

---

# Log Out

When you have finished using PCIRC:

1. Click your user profile or **Logout**.
2. Close the browser if using a shared computer.

---

# Next Steps

Continue with the following documentation:

- User Guide
- Administrator Guide
- Database
- Backup & Restore
- Security
- Troubleshooting

---

# Tips

- Use descriptive asset names.
- Keep warranty information up to date.
- Regularly back up the database.
- Remove unused user accounts.
- Use strong passwords for administrator accounts.
- Keep Python packages updated.

---

# Need Help?

If you encounter any issues:

- Review the Troubleshooting guide.
- Search existing GitHub Issues.
- Open a new Issue if you discover a bug or have a feature request.

Thank you for using **PCIRC Community Edition**!