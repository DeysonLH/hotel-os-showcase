# Hotel OS

A Windows app that runs a small hotel on one computer, with no internet connection: bookings, front desk, housekeeping, cash register and reports.

[Versión en español](README.es.md)

> This is a commercial product, so the source code is private. This page shows what it does and how it is built.

![Dashboard](screenshots/dashboard.png)

## What it does

- **Room calendar** for 7, 15 or 30 days that blocks overlapping bookings and rooms over capacity.
- **Front desk:** check-in, check-out, room changes and extended stays.
- **Housekeeping:** rooms are marked dirty at check-out and can be blocked by date.
- **Payments and cash register:** partial payments, refunds, and a daily close that shows any difference.
- **Reports** in CSV and PDF, and backups that are checked before they are restored.
- **Two roles:** administrator and front desk.

| Availability | Bookings |
|---|---|
| ![Availability](screenshots/availability.png) | ![Bookings](screenshots/bookings.png) |

## How it is built

| Part | Decision |
|---|---|
| App | Tauri 2 with a Rust core and a React + TypeScript interface |
| Data | Local SQLite with versioned migrations, so updates keep the hotel's records |
| Bookings | Overlap and capacity are checked inside one database transaction |
| Money | Stored as whole cents to avoid rounding errors |
| Delivery | One Windows installer that works offline |

## Status

Version 0.4.1. The installer builds and 13 Rust tests pass, according to the project's test report. Testing on a clean Windows computer is still pending. The app does not process cards or issue tax receipts. All names and figures shown are fictional.

---
© 2026 Deyson Loroña. Published for portfolio review. All rights reserved: no permission is granted to copy, sell or redistribute this work.
