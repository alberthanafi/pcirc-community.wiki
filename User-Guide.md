# User Guide

Welcome to the **PCIRC Community Edition User Guide**.

This guide explains how to use the core features of **PCIRC (Property & Configuration Inventory Resource Center)**.

---

# Overview

PCIRC helps organizations manage:

- IT Assets
- Equipment Inventory
- Configuration Records
- Asset Photos
- Warranty Information
- User Accounts
- Audit History

---

# Logging In

1. Open your web browser.
2. Navigate to the PCIRC server.

```
http://127.0.0.1:5000
```

3. Enter your username and password.
4. Click **Login**.

---

# Dashboard

The Dashboard provides an overview of your inventory.

Typical information includes:

- Total Assets
- Asset Categories
- Warranty Status
- Recently Added Assets
- Recent Activities

Use the dashboard to quickly monitor the current inventory status.

---

# Asset Management

Navigate to:

```
Asset Management
```

Available actions:

- View Assets
- Add Asset
- Edit Asset
- Delete Asset (Administrator only)

Each asset contains information such as:

- Asset Name
- Category
- Brand
- Model
- Serial Number
- Location
- Purchase Date
- Warranty Period
- Status

---

# Adding an Asset

1. Click **Add Asset**.
2. Complete the required fields.
3. Verify the information.
4. Click **Save**.

The asset will immediately appear in the inventory.

---

# Editing an Asset

1. Search for the asset.
2. Open Asset Details.
3. Click **Edit**.
4. Update the information.
5. Click **Save**.

Changes are recorded in the Audit History.

---

# Deleting an Asset

Administrators can remove assets by:

1. Opening the asset.
2. Clicking **Delete**.
3. Confirming the deletion.

Deleted assets cannot be recovered unless restored from a backup.

---

# Searching Assets

Use the search bar to locate assets by:

- Asset Name
- Serial Number
- Brand
- Model
- Category
- Location

Filters can be combined for more accurate results.

---

# Photo Management

Each asset can include one or more photos.

To upload a photo:

1. Open the asset.
2. Select **Photo Management**.
3. Click **Upload**.
4. Select an image.
5. Save.

Supported formats include:

- JPG
- JPEG
- PNG
- WEBP

---

# Warranty Tracking

Warranty information includes:

- Vendor
- Start Date
- Expiry Date
- Remaining Days

Expired warranties are highlighted for easy identification.

---

# Audit History

Every important action is logged.

Examples include:

- Asset Created
- Asset Updated
- Asset Deleted
- User Created
- Password Changed

Audit records cannot be modified through the application.

---

# User Management

Depending on your permissions, you may:

- View Users
- Create Users
- Update User Information
- Reset Passwords

Only Administrators have full user management privileges.

---

# User Roles

## Administrator

Can:

- Manage Assets
- Manage Users
- View Audit History
- Configure the System

---

## ICT

Can:

- View Assets
- Create Assets
- Update Assets
- Upload Photos

Cannot:

- Delete Users
- Change System Configuration

---

## Viewer

Can:

- View Assets
- Search Inventory
- View Dashboard

Cannot modify data.

---

# Best Practices

- Keep asset information accurate.
- Update warranty details regularly.
- Upload clear asset photos.
- Use descriptive asset names.
- Verify serial numbers before saving.
- Log out when using shared computers.

---

# Frequently Asked Questions

### Can multiple users use PCIRC simultaneously?

Yes.

---

### Can I upload multiple asset photos?

Yes, if the feature is enabled.

---

### Can deleted assets be restored?

Only from a database backup.

---

### Does PCIRC support mobile devices?

Yes.

The interface is responsive and works on modern web browsers.

---

# Need Help?

If you experience problems:

- Review the Troubleshooting page.
- Search existing GitHub Issues.
- Create a new Issue if necessary.

---

# Related Documentation

- Installation
- Quick Start
- Administrator Guide
- Security
- Backup & Restore
- FAQ

---

**Copyright © 2026 Hanafi Mohd Radi**

PCIRC – Property & Configuration Inventory Resource Center