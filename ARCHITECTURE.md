# Architecture Overview

NSPTripPlannerBot uses a **hybrid serverless + lightweight relay** design so the user-facing experience stays fast, scalable, and always available while still supporting real-world bank notifications and standard SMTP email delivery.

---

## System Components

```mermaid
flowchart TB
  subgraph TG["Telegram"]
    U["Members (DM / Group)"]
    G["Class / Team Group"]
    B["Bank Notification Bot"]
  end

  subgraph CLOUD["Serverless Core (Always-On)"]
    H["Bot Webhook Handlers"]
    API["Authenticated Mini App API"]
    DB[("Relational Cloud Database")]
    Q["Email Outbox & Command Queue"]
    SCH["Optional Weekly Schedule"]
    WEB["Telegram Mini App UI"]
  end

  subgraph RELAY["Private Companion Relay (Optional)"]
    L["Receipt Listener"]
    S["SMTP Mail Worker"]
    SYNC["Identity Sync"]
  end

  U <--> H
  U <--> WEB
  WEB <--> API
  H <--> DB
  API <--> DB
  SCH --> Q
  H --> Q
  B -.->|"optional auto-capture"| L
  L -->|"idempotent HTTPS"| API
  S <-->|"poll & ACK"| Q
  SYNC -->|"stable user IDs"| API
  G <--> H
```

---

## Why Hybrid?

1. **Fast Serverless Core**
   - Bot commands, group buttons, the Mini App UI, and the relational ledger all run on serverless infrastructure with zero manual server patching for end users.
   - Admin authorization relies on **platform-verified Telegram user identity** — no shared passwords to leak or forget.

2. **Optional Private Relay**
   - Standard Telegram Bot API bots cannot read messages posted by other bots or scan group history. A minimal companion relay handles optional automatic receipt capture, periodic Telegram identity refreshes, and reliable outbound SMTP email delivery (with QR attachment).
   - If a team does not need auto-capture or SMTP, the serverless core works cleanly on its own using manual entries, forwarded receipts, and Telegram-only reminders.

3. **Zero Split-Brain Ledger**
   - Earlier spreadsheet-based trackers suffered from totals drifting out of sync between the bot, the sheet, and reminders.
   - NSPTripPlannerBot stores **one authoritative relational transaction ledger**. The Overview, Weekly Sheet, Leaderboard, Personal Balance, Reminders, and CSV exports are all calculated live from the same source of truth.

4. **Dynamic Configuration**
   - Groups, minimum recording thresholds (USD / KHR), exchange rate, allowed payment sender IDs, reminder templates, celebration messages, and relay sync intervals are all editable inside **Admin → Settings** and propagate automatically with no restarts.

---

## Security & Reliability Principles

- **Duplicate Prevention** — every bank transaction ID is stored idempotently so retries and catch-up scans never double-count a payment.
- **Conservative Name Matching** — ambiguous or unknown payer names are never guessed; they land in the **Unmatched** queue for admin review.
- **Privacy by Default** — non-admin users never see other members' email addresses, phone numbers, admin tools, or internal relay health.
- **User-Locked Group Buttons** — group menu buttons are bound to the requester (or admins) with anti-spam rate limiting.
- **Durable Retry Queue** — temporary network outages queue events locally and replay them automatically once connectivity returns.
- **Encrypted Optional Pairing** — self-service companion sessions are paired over a scrubbed, short-lived command queue (no new public inbound ports), stored encrypted at rest, strictly scoped to one workspace's group, and wipeable on demand.
- **Bounded Rotating Logs** — companion relay logs rotate automatically to prevent runaway disk growth.
- **Lean Cloud Storage** — inline QR payloads used for outbound emails are automatically cleared once delivery is confirmed.
