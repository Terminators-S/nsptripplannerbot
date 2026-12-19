# Feature Guide

## For Class & Team Members

- **Trip Overview** — See the total pool saved, overall progress bar, weekly goal, expected-to-date milestone, completed count, and quick payment link.
- **My Savings Card** — Your own progress, shortfall vs. schedule (or green *On Track* / *Goal Reached* status), and remaining amount to hit 100%.
- **Weekly Savings Sheet** — Scrollable `W1..Wn` matrix with sticky names, Khmer & English name search, live column totals, and current-week highlight.
- **Live Leaderboard** — Ranked by total saved or completion percentage, with tie-breaking by whoever reached 100% earliest.
- **Payments Feed** — Transparent log of recent verified deposits (personal contact details hidden).
- **Bot Commands** — `/trip` (hub), `/balance` (personal card), `/leaderboard` (ranking), `/help`.

---

## For Trip Admins

- **Multi-Trip Campaigns**
  - Create reusable trips (`draft`, `active`, `completed`, `archived`).
  - Clone an existing roster into a brand-new trip in one click.
  - Configure name, start date, total goal, weekly target, currency, KHR/USD exchange rate, payment link, optional QR image URL, and group chat ID.
  - Optional weekly auto-remind schedule (off by default).
- **Member Management**
  - Full add / edit / deactivate support with English & Khmer names, email, phone, Telegram `@username`, stable Telegram user ID, and **custom per-member goal** overrides.
  - **1-tap single-member Remind** right from the roster.
- **Payments & Reconciliation**
  - Automatic English & Khmer payer matching with USD/KHR conversion.
  - Manual payment logging (USD or KHR) with optional week remarks (e.g., `week 2`).
  - Filterable ledger (`Unmatched` / `Matched` / `All`) + search by name, sender, or transaction ID.
  - One-tap assign/reassign for unmatched transactions.
- **Reminders & Email Outbox**
  - Toggle Email and/or Telegram group reminders independently.
  - Customizable HTML email template, subject line, sender name, minimum shortfall threshold, duplicate prevention window, and Telegram mention template.
  - Built-in **Preview (dry-run)**, **Send All**, **Test Email**, and **Test Telegram Group Post**.
  - Stable `tg://user?id=...` mentions keep working even when a member changes their `@username`.
  - Durable **Email Outbox** with status tracking (`pending` / `sending` / `sent` / `failed`) and **Retry Failed**.
- **Global System & Relay Settings**
  - Minimum USD & KHR thresholds to record.
  - Default exchange rate & catch-up scan limit.
  - Allowed payment bot sender IDs & target group IDs.
  - Toggle for admin-forwarded group receipts & 100% goal celebration template.
  - Live admin ID management with anti-lockout protection.
  - Configurable identity sync, SMTP polling, and heartbeat intervals.
- **Exports & Diagnostics**
  - 1-tap CSV export in the Mini App and `/export` in Telegram (delivers UTF-8 CSV file directly in chat).
  - `/status`, `/syncusers`, `/checkmissed`, and `/sync_missed` commands.
  - Live **Hybrid Relay Status** indicators (`Online` / `Offline`).
