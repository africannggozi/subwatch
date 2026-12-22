# SubWatch

A lightweight, privacy-first web app for monitoring recurring subscriptions across currencies (`USD`, `NGN`, `GBP`, `EUR`), comparing upgrade/downgrade tiers, exporting `.ics` renewal reminders, and walking through guided cancellations.

**Live app:** https://africannggozi.github.io/subwatch/

## Features
- **Multi-currency tracking** with editable exchange rates (`USD`, `NGN`, `GBP`, `EUR`)
- **Spend analytics** with interactive category donut chart & 12-month billing cashflow projection
- **Smart savings detection** for low-use/unused services, annual billing discounts, and overlapping categories
- **Guided Cancel Assistant** with service-specific checklists, official billing links, and copyable email templates
- **Plan Upgrade / Downgrade Comparator** with Monthly vs. Yearly toggle and live budget impact preview
- **Renewal Calendar** with `.ics` reminder export (Apple Calendar, Google Calendar, Outlook)
- **Local-first privacy** — all data is stored in your browser's `localStorage` with CSV/JSON export & import
- **Light & dark mode** with automatic system detection and manual header toggle

## Hosting
Static site — open `index.html` directly or deploy via GitHub Pages. No build step or backend required.
