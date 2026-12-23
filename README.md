# 🧾 Sign Point Invoice Studio

**Sign Point Invoice Studio** is a modern, desktop billing, invoicing, and sales analytics OS built specifically for **SIGN POINT ADVERTISING** (Doha, Qatar). Designed with a sleek **iOS Crystal Glassmorphism** dark interface, it streamlines invoice generation, dynamic cloud-synced QR verification, automated payment lifecycle emails, and real-time cash-flow tracking.

![Version](https://img.shields.io/badge/version-1.0.4-38bdf8?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-Windows%20(x64)-0284c7?style=for-the-badge)
![Framework](https://img.shields.io/badge/built%20with-Electron%20%7C%20JavaScript-10b981?style=for-the-badge)
# 🧾 Sign Point Invoice Studio

**Sign Point Invoice Studio** is a modern, desktop billing, invoicing, and sales analytics OS built specifically for **SIGN POINT ADVERTISING** (Doha, Qatar). Designed with a sleek **iOS Crystal Glassmorphism** dark interface, it streamlines invoice generation, dynamic cloud-synced QR verification, automated payment lifecycle emails, monthly owner reporting, daily overdue alerts, and real-time cash-flow tracking.

![Version](https://img.shields.io/badge/version-1.0.5-38bdf8?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-Windows%20(x64)-0284c7?style=for-the-badge)
![Framework](https://img.shields.io/badge/built%20with-Electron%20%7C%20JavaScript-10b981?style=for-the-badge)

---

## ✨ Key Features

### Billing, PDF & Verification
* **📄 Branded A4 PDF Invoice Generation:** Automatically aligns customer details, itemized product/service tables, size specifications, discounts, and amount-in-words onto the official **SIGN POINT ADVERTISING** letterhead using `pdf-lib`.
* **🔴 Official PAID Stamp Integration:** Automatically places a crisp red **PAID** seal beneath the item description table when an invoice is paid in full (`Due = 0`), or when pending balances are later settled via **Clear / Update Due**.
* **📲 Dynamic Cloud-Synced QR Codes:** Generates a live QR code on every invoice linked to Cloudinary-hosted PDF receipts. Whenever a **Due** or **Advance** invoice is updated or paid off, the PDF regenerates, uploads a fresh copy, and updates the QR code automatically to reflect the latest **FULL PAID** status.

### Automation, Alerts & Analytics
* **📊 Automated Monthly Sales Report *(New in v1.0.5)*:** On the first launch of each new month, automatically compiles the previous month's complete sales summary (total invoices, billed sales, cash collected, pending dues, and itemized breakdown) and emails it to both co-owners via `Nodemailer` with duplicate-prevention tracking (`lastMonthlyReportMonth`).
* **🔔 Daily Due Payment Alert System *(New in v1.0.5)*:** Displays a daily reminder popup once per day upon launch whenever outstanding balances (`Due > 0`) exist—showing total overdue amount, customer details, and an inline **Clear Due** action button for immediate settlement.
* **📧 Automated Payment Lifecycle Emails:** Sends instant PDF receipts and payment status updates (**Full Paid**, **Advance**, **Due**, and **Clear / Update Due**) directly to both co-owners and the customer.
* **👥 Smart Customer Management:** Assigns unique auto-incrementing customer IDs (`SP-CUST-0001`), supports instant lookup by ID, name, or phone number, and displays each returning customer's complete purchase and due history.
* **📈 Cash-Collected Sales Analytics & Revenue Graph:** Tracks actual collected cash (**Full Paid + Advance Paid**, excluding unpaid dues) with interactive 1-Day, 1-Week, 1-Month, 1-Year, and custom date-range filters.
* **🔄 Seamless Background Auto-Updater:** Integrated with `electron-updater` and GitHub Releases so every office workstation stays up to date automatically without losing local records.

---

## 🏢 Business Profile

* **Company:** SIGN POINT ADVERTISING
* **Location:** Umm Al Seneem, Safwa - Landmark 01, Shop No 108, The Commercial Avenue, Doha, Qatar
* **C.R. No:** `248063`
* **Contact:** `+974 5053 9436`

---

## 📥 Installation & Auto-Updates

1. Go to the **[Releases](https://github.com/rickoas/signpoint-invoice-updater/releases)** section of this repository.
2. Under the **Latest (`1.0.5`)** release, download the Windows setup installer executable.
3. Run the installer on Windows. Existing customer records, invoice history, and payment states remain preserved across updates.
4. Once installed, future updates download automatically in the background whenever the app is opened with an active internet connection.

---

## 🛠️ Tech Stack

* **Desktop Runtime:** Electron
* **Frontend UI:** HTML5, CSS3 (iOS Glassmorphism & Custom Vector SVG Icons), Vanilla JavaScript
* **PDF & QR Engine:** `pdf-lib`, `qrcode`, `number-to-words`
* **Cloud & Notifications:** Cloudinary API, `nodemailer` (SMTP)
* **Distribution:** `electron-builder` & `electron-updater` via GitHub Releases

---

## 👨‍💻 Developer

Developed & maintained by **Md Raihan Islam**

---

## ✨ Key Features

* **📄 Branded A4 PDF Invoice Generation:** Automatically aligns customer details, itemized product/service tables, size specifications, discounts, and amount-in-words onto the official **SIGN POINT ADVERTISING** letterhead using `pdf-lib`.
* **🔴 Official PAID Stamp Integration:** Automatically places a crisp red **PAID** seal beneath the item description table when an invoice is paid in full (`Due = 0`), or when pending balances are later settled via **Clear / Update Due**.
* **📲 Dynamic Cloud-Synced QR Codes:** Generates a live QR code on every invoice linked to cloud-hosted PDF receipts. Whenever a **Due** or **Advance** invoice is updated or paid off, the PDF regenerates and the QR code updates automatically to reflect the latest **FULL PAID** status.
* **📧 Automated Email Dispatch (`Nodemailer`):** Sends instant PDF receipts and payment status updates (**Full Paid**, **Advance**, **Due**, and **Clear / Update Due**) directly to both co-owners and the customer.
* **👥 Smart Customer Management:** Assigns unique auto-incrementing customer IDs (`SP-CUST-0001`), supports instant lookup by ID, name, or phone number, and displays each returning customer's complete purchase and due history.
* **📊 Cash-Collected Sales Analytics & Revenue Graph:** Tracks actual collected cash (**Full Paid + Advance Paid**, excluding unpaid dues) with interactive 1-Day, 1-Week, 1-Month, 1-Year, and custom date-range filters.
* **🔄 Seamless Background Auto-Updater:** Integrated with `electron-updater` and GitHub Releases so every office workstation stays up to date automatically.

---

## 🏢 Business Profile

* **Company:** SIGN POINT ADVERTISING
* **Location:** Umm Al Seneem, Safwa - Landmark 01, Shop No 108, The Commercial Avenue, Doha, Qatar
* **C.R. No:** `248063`
* **Contact:** `+974 5053 9436`

---# 🧾 Sign Point Invoice Studio

**Sign Point Invoice Studio** is a modern, desktop billing, invoicing, and sales analytics OS built specifically for **SIGN POINT ADVERTISING** (Doha, Qatar). Designed with a sleek **iOS Crystal Glassmorphism** dark interface, it streamlines invoice generation, dynamic cloud-synced QR verification, automated payment lifecycle emails, monthly owner reporting, daily overdue alerts, and real-time cash-flow tracking.

![Version](https://img.shields.io/badge/version-1.0.5-38bdf8?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-Windows%20(x64)-0284c7?style=for-the-badge)
![Framework](https://img.shields.io/badge/built%20with-Electron%20%7C%20JavaScript-10b981?style=for-the-badge)

---

## ✨ Key Features

### Billing, PDF & Verification
* **📄 Branded A4 PDF Invoice Generation:** Automatically aligns customer details, itemized product/service tables, size specifications, discounts, and amount-in-words onto the official **SIGN POINT ADVERTISING** letterhead using `pdf-lib`.
* **🔴 Official PAID Stamp Integration:** Automatically places a crisp red **PAID** seal beneath the item description table when an invoice is paid in full (`Due = 0`), or when pending balances are later settled via **Clear / Update Due**.
* **📲 Dynamic Cloud-Synced QR Codes:** Generates a live QR code on every invoice linked to Cloudinary-hosted PDF receipts. Whenever a **Due** or **Advance** invoice is updated or paid off, the PDF regenerates, uploads a fresh copy, and updates the QR code automatically to reflect the latest **FULL PAID** status.

### Automation, Alerts & Analytics
* **📊 Automated Monthly Sales Report *(New in v1.0.5)*:** On the first launch of each new month, automatically compiles the previous month's complete sales summary (total invoices, billed sales, cash collected, pending dues, and itemized breakdown) and emails it to both co-owners via `Nodemailer` with duplicate-prevention tracking (`lastMonthlyReportMonth`).
* **🔔 Daily Due Payment Alert System *(New in v1.0.5)*:** Displays a daily reminder popup once per day upon launch whenever outstanding balances (`Due > 0`) exist—showing total overdue amount, customer details, and an inline **Clear Due** action button for immediate settlement.
* **📧 Automated Payment Lifecycle Emails:** Sends instant PDF receipts and payment status updates (**Full Paid**, **Advance**, **Due**, and **Clear / Update Due**) directly to both co-owners and the customer.
* **👥 Smart Customer Management:** Assigns unique auto-incrementing customer IDs (`SP-CUST-0001`), supports instant lookup by ID, name, or phone number, and displays each returning customer's complete purchase and due history.
* **📈 Cash-Collected Sales Analytics & Revenue Graph:** Tracks actual collected cash (**Full Paid + Advance Paid**, excluding unpaid dues) with interactive 1-Day, 1-Week, 1-Month, 1-Year, and custom date-range filters.
* **🔄 Seamless Background Auto-Updater:** Integrated with `electron-updater` and GitHub Releases so every office workstation stays up to date automatically without losing local records.

---

## 🏢 Business Profile

* **Company:** SIGN POINT ADVERTISING
* **Location:** Umm Al Seneem, Safwa - Landmark 01, Shop No 108, The Commercial Avenue, Doha, Qatar
* **C.R. No:** `248063`
* **Contact:** `+974 5053 9436`

---

## 📥 Installation & Auto-Updates

1. Go to the **[Releases](https://github.com/rickoas/signpoint-invoice-updater/releases)** section of this repository.
2. Under the **Latest (`1.0.5`)** release, download the Windows setup installer executable.
3. Run the installer on Windows. Existing customer records, invoice history, and payment states remain preserved across updates.
4. Once installed, future updates download automatically in the background whenever the app is opened with an active internet connection.

---

## 🛠️ Tech Stack

* **Desktop Runtime:** Electron
* **Frontend UI:** HTML5, CSS3 (iOS Glassmorphism & Custom Vector SVG Icons), Vanilla JavaScript
* **PDF & QR Engine:** `pdf-lib`, `qrcode`, `number-to-words`
* **Cloud & Notifications:** Cloudinary API, `nodemailer` (SMTP)
* **Distribution:** `electron-builder` & `electron-updater` via GitHub Releases

---

## 👨‍💻 Developer

Developed & maintained by **Md Raihan Islam**


## 📥 Installation & Auto-Updates

1. Go to the **[Releases](https://github.com/rickoas/signpoint-invoice-updater/releases)** section of this repository.
2. Under the **Latest** release, download **`Sign-Point-Invoice-Studio-Setup-1.0.4.exe`**.
3. Run the installer on Windows. Existing customer and invoice records stored locally remain preserved across updates.
4. Once installed, future updates download automatically in the background whenever the app is opened with an active internet connection.

---

## 🛠️ Tech Stack

* **Desktop Runtime:** Electron
* **Frontend UI:** HTML5, CSS3 (iOS Glassmorphism & Custom Vector SVG Icons), Vanilla JavaScript
* **PDF & QR Engine:** `pdf-lib`, `qrcode`, `number-to-words`
* **Cloud & Notifications:** Cloudinary API, `nodemailer` (SMTP)
* **Distribution:** `electron-builder` & `electron-updater` via GitHub Releases

---

## 👨‍💻 Developer

Developed & maintained by **Md Raihan Islam**
