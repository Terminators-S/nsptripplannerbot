# Feature Guide

## For Class & Team Members

- **Trip Overview** — See the total pool saved, overall progress bar, weekly goal, expected-to-date milestone, completed count, and quick payment link.
- **My Savings Card** — Your own progress, shortfall vs. schedule (or green *On Track* / *Goal Reached* status), and remaining amount to hit 100%.
- **Weekly Savings Sheet** — Scrollable `W1..Wn` matrix with sticky names, Khmer & English name search, live column totals, and current-week highlight.
- **Live Leaderboard** — Ranked by total saved or completion percentage, with tie-breaking by whoever reached 100% earliest.
- **Payments Feed** — Transparent log of recent verified deposits (personal contact details hidden).
- **Bot Commands** — `/start`, `/trip`, `/menu`, `/balance`, `/leaderboard`, `/link`, `/help`.

---

## For Trip Admins

- **Guided Onboarding & Multi-Workspace RBAC**
  - Interactive role picker after `/start` (Member vs. Group Admin / Organizer).
  - Isolated multi-group workspaces with **Owner**, **Treasurer**, and **Member** roles, immutable audit trail, and a live **7-step Setup Checklist**.
  - Safe undo/delete for secondary workspaces and automatic verified profile sync (name, `@username`, avatar, DM access) when users launch the Mini App.
- **Multi-Trip Campaigns & QR Management**
  - Create reusable trips (`draft`, `active`, `completed`, `archived`).
  - Clone an existing roster into a brand-new trip in one click.
  - Configure name, start date, total goal, weekly target, currency, KHR/USD exchange rate, payment link, group chat ID, and **upload a payment QR image** directly in the Mini App (or via `/setqr` in Telegram).
  - Optional weekly auto-remind schedule (off by default).
- **Configurable Group Messages & Bot Behavior**
  - Choose **English**, **Khmer**, or **Bilingual (EN + KM)** group responses.
  - Control reply destination (`group`, `DM first with fallback`, or `DM only`), quiet mode, auto-delete timers, direct Mini App launch buttons inside groups, and custom HTML message templates.
- **Member Management**
  - Full add / edit / deactivate support with English & Khmer names, email, phone, Telegram `@username`, stable Telegram user ID, and **custom per-member goal** overrides.
  - **1-tap single-member Remind** right from the roster.
- **Payments & Reconciliation**
  - Automatic English & Khmer payer matching with USD/KHR conversion.
  - Manual payment logging (USD or KHR) with optional week remarks (e.g., `week 2`).
  - Void & restore actions for immutable financial auditing (plus owner-only hard delete when needed).
  - Filterable ledger (`Unmatched` / `Matched` / `All`) + search by name, sender, or transaction ID.
  - One-tap assign/reassign for unmatched transactions.
- **Reminders, QR Alerts & Delivery Tracking**
  - Toggle Email and/or Telegram group reminders independently.
  - Customizable HTML email template, subject line, sender name, minimum shortfall threshold, duplicate prevention window, and Telegram mention template.
  - Uploaded trip QR code is automatically attached to both Telegram group reminder alerts and HTML SMTP emails.
  - Built-in **Preview (dry-run)**, **Send All**, `/remind` group command, **Test Email**, and **Test Telegram Group Post**.
  - Stable `tg://user?id=...` mentions keep working even when a member changes their `@username`.
  - Live **Delivery Tracking** directly inside **Admin → Reminders** (plus full history in **Audit**) showing sent/pending/failed emails, Telegram `@mention` dispatches, and **Retry Failed**.
- **Optional Self-Service Auto-Inspection (Telethon Pairing)**
  - Workspace owners can optionally pair a personal Telegram account in **Admin → Team** (phone → OTP → optional 2FA) for automated bank-bot receipt capture inside their group.
  - Auth credentials are scrubbed immediately after pickup and sessions are encrypted at rest on the companion relay, with one-tap **Disconnect & Wipe**.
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
