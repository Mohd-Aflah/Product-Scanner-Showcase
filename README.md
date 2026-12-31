<p align="center">
  <img src="screenshots/icon.png" width="112" alt="Product Scanner icon" />
</p>

<h1 align="center">Product Scanner</h1>

<p align="center">
  Offline inventory and point of sale for small shops: scan a barcode, see the product, sell it.
</p>

<p align="center">
  <a href="../../releases/latest"><b>Download the Android app (APK)</b></a> &nbsp;·&nbsp; <b>Google Play:</b> coming soon &nbsp;·&nbsp; <a href="PRIVACY.md">Privacy policy</a>
</p>

<p align="center">
  The app's source code is private; this repository holds only its public page.
</p>

---

<p align="center">
  <img src="screenshots/01-dashboard.png" width="240" alt="Dashboard" />
  <img src="screenshots/04-new-sale.png" width="240" alt="New sale" />
  <img src="screenshots/02-products.png" width="240" alt="Products" />
</p>

## What it does

- **Fast, accurate scanning.** EAN-13, EAN-8, UPC-A/E, Code 128/39/93, ITF-14, Codabar, QR and DataMatrix. Codes with a check digit are accepted on the first read; others must read the same twice, which filters out camera misreads. Torch, zoom and manual entry included.
- **Works with hardware scanners.** USB and Bluetooth barcode scanners work in search and at the till.
- **Point of sale.** Scan items into a cart, take cash or card, apply a discount, see the change due and share a receipt. The cart never sells more than you have in stock.
- **Stock In.** Scan deliveries to add stock in bulk.
- **Products.** Prices with VAT, margin, low-stock alerts, categories, search, filters and sorting.
- **Sales history.** Daily totals and profit, invoice details, and void (returns items to stock).
- **Smart Reorder.** Suggests what to buy, and how much, from your last 30 days of sales.
- **Ask Your Shop.** Ask "What sold best this week?", "Who owes me money?" or "Anything unusual?" and get the answer from your own records. An optional open-source AI model (491 MB) runs on the phone itself, so questions never leave it.
- **Reports and credit book.** Sales, profit, VAT and best sellers, and who owes you money.
- **Backup.** Save everything to one file and restore it on another phone.
- **Excel.** Export products and sales to .xlsx and import from any spreadsheet with recognisable column names.
- **Private by design.** Works fully offline. Your data stays on your phone: no account, no ads, no tracking.
- **Light and dark themes**, adjustable text size, and updates delivered automatically.

## Install

1. On your Android phone, open the [latest release](../../releases/latest) and download **Product-Scanner-1.2.0.apk**. If the phone says it is not compatible, use the **32bit-older-phones** file.
2. Open the file. If Android asks, allow your browser to install apps.
3. Open Product Scanner and add your first product.

Needs Android 7.0 or newer. The Google Play version will be signed differently, so to switch to it later, make a backup in the app, uninstall this version, install from Google Play and restore the backup.

## Built with

React Native, Expo and TypeScript, SQLite for on-device storage, llama.cpp with Qwen2.5 0.5B for the optional on-device AI, and EAS Update for automatic updates.

## Screenshots

| Dashboard | Products | Product |
| :---: | :---: | :---: |
| <img src="screenshots/01-dashboard.png" width="220" alt="Dashboard" /> | <img src="screenshots/02-products.png" width="220" alt="Products" /> | <img src="screenshots/03-product-details.png" width="220" alt="Product details" /> |
| **New sale** | **Sales history** | **Invoice** |
| <img src="screenshots/04-new-sale.png" width="220" alt="New sale" /> | <img src="screenshots/05-sales-history.png" width="220" alt="Sales history" /> | <img src="screenshots/06-invoice.png" width="220" alt="Invoice" /> |
| **Settings** | **Dark mode** | |
| <img src="screenshots/07-settings.png" width="220" alt="Settings" /> | <img src="screenshots/08-dashboard-dark.png" width="220" alt="Dashboard in dark mode" /> | |

## Support

Found a problem or have an idea? [Open an issue](../../issues).

---

© 2026 Mohammed Aflah. All rights reserved. The app's source code is private; this repository holds only its public page.
