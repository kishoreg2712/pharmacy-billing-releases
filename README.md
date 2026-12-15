# Pharmacy Billing for Windows

Billing, stock, GST invoices and reports for pharmacies, as one Windows program with its own database.
App developed by Akira Technologies.

## Download

Open **[Releases](../../releases/latest)** and download one of these:

- **`Pharmacy Billing Setup <version>.exe`**: the installer (recommended).
- **`Pharmacy Billing-<version>-win-x64.zip`**: runs without installing. Unzip it to a folder you can write to
  (right-click > Extract All), then open `Pharmacy Billing.exe`.

Needs Windows 10 or 11 (64-bit). About 200 MB of disk space for the app, plus space for your data and backups.

## Install

1. Run the installer. Windows may say **"Windows protected your PC"** because the app is not yet code-signed:
   click **More info**, then **Run anyway**.
2. On first start, create the owner's login and choose the number of shops.
3. The owner then names the shops, adds staff and sets up receipts in **Settings**.

**Updating:** install the new version over the old one. Your data is kept and updated on the next start.

**Moving to a new computer or after a disk failure:** on the first-start page choose
**Restore from a backup instead**.

## Check the download (optional)

Each release lists the SHA-256 checksum of every file in `SHA256SUMS.txt`. In PowerShell:

    Get-FileHash ".\Pharmacy Billing Setup 0.3.0.exe"

The result must match the line for that file.
