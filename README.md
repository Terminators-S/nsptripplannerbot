# NSPTripPlannerBot

**A smart, Telegram-native group savings tracker & trip planner** for classes, student clubs, and teams preparing for an upcoming trip.

> **Try it right now (no install, no login):**
> **[Launch Interactive Demo](https://terminators-s.github.io/nsptripplannerbot/)**

> [!NOTE]
> This public repository is a **product showcase, documentation hub, and interactive demo** only. The backend, bot, and relay **source code remain private**.

---

## Why NSPTripPlannerBot?

Organizing a class or team trip usually turns into messy spreadsheets, lost bank transfer screenshots, and manual follow-ups. **NSPTripPlannerBot** keeps everything in one place right inside Telegram:

- **Real-time saving targets** — set a trip goal, start date, and weekly target (e.g., `$3.50/week` toward `$100.00`).
- **Auto-computed Weekly Sheet** — spreadsheet-style `W1..Wn` matrix with totals, shortfalls, search, and 1-tap CSV export.
- **Live Leaderboard** — motivates the team with progress bars, tie-breaks by who hits 100% first, and privacy controls (`full` / `initials` / `first` name or admin-only).
- **Automated Payment Tracking** — converts KHR/USD automatically, matches payers (English & Khmer names), prevents duplicates, and routes unknown payers to an admin reconciliation queue.
- **Smart Reminders** — sends targeted Telegram mentions (using stable user IDs even when `@usernames` change) plus styled HTML emails with QR code attachment.
- **Multi-Workspace Enterprise Isolation** — run unlimited isolated class/team groups with Owner / Treasurer / Member RBAC, guided onboarding, live 7-step setup checklist, immutable audit trail, and safe workspace undo/delete.
- **Direct Mini App Launchers & Localization** — configurable English, Khmer, or bilingual group messages, reply routing (`group` / `DM fallback` / `DM only`), quiet mode, auto-delete timers, and direct Mini App launch buttons inside groups.
- **QR Upload & Smart Reminders** — upload a payment QR image right inside the Mini App (or via `/setqr`), automatically included in Telegram group reminders and HTML SMTP emails, with live **Delivery Tracking** for emails & `@mentions`.
- **Optional Self-Service Auto-Inspection** — workspace owners can opt into encrypted, per-workspace bank-bot receipt monitoring directly from **Admin → Team** (with immediate payload scrubbing and one-tap disconnect & wipe).
- **Zero-downtime Admin Settings** — manage groups, minimum thresholds, exchange rates, templates, and celebration alerts straight from the Telegram Mini App.
- **Reusable Multi-Trip Campaigns** — run unlimited trips (`draft`, `active`, `completed`, `archived`) and clone rosters with one tap.

---

## How It Works (High-Level Architecture)

```mermaid
flowchart LR
  M["Class / Team Members"] -->|"Bot & Mini App"| C["Serverless Bot & Cloud DB"]
  A["Trip Admin"] -->|"Verified Telegram Admin"| C
  C -->|"Live Views"| V["Overview · Weekly Sheet · Ranking · Payments"]
  P["Bank Bot Receipt (optional)"] -->|"Private Relay Daemon"| C
  C -->|"Durable Email Outbox"| E["SMTP Reminder Delivery"]
```

Read the full breakdown in [ARCHITECTURE.md](ARCHITECTURE.md) and [FEATURES.md](FEATURES.md).

---

## Interactive Demo

Open the **[Interactive Demo](https://terminators-s.github.io/nsptripplannerbot/)** to test every screen using fictional sample data:

1. **Overview** — pool progress bar, personal savings card, KPIs, and top savers.
2. **Sheet** — mobile-friendly weekly savings matrix with search & CSV download.
3. **Ranking** — live leaderboard with completion badges & percentage progress.
4. **Payments** — recent payments ledger with currency & status indicators.
5. **Admin** — try creating a trip, adding a member, recording/assigning a payment, previewing reminders, tweaking global settings, and resetting the sandbox.

*(Everything in the demo runs locally inside your browser with fake sample data — nothing is sent to any server.)*

---

## Request Access / Feedback

- **Want to try this for your class or team?** Open a [Request Access issue](../../issues/new?template=request_access.md).
- **Found a bug or have an idea?** Use [Bug Report](../../issues/new?template=bug_report.md) or [Feature Request](../../issues/new?template=feature_request.md).

---

## Disclaimers & License

- **Proprietary / All Rights Reserved** — see [LICENSE](LICENSE), [TERMS.md](TERMS.md), and [PRIVACY.md](PRIVACY.md).
- **No Custody of Funds** — NSPTripPlannerBot is strictly a tracking, reconciliation, and reminder tool. It does not hold, receive, or process money.
- **No Affiliation** — Not affiliated with or endorsed by Telegram or ABA Bank. Any referenced bank or platform names are trademarks of their respective owners.
