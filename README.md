<div align="center">

# ✈️ NSPTripPlannerBot

### The Telegram-Native Savings & Trip Operating System for Classes, Clubs & Teams

**Stop chasing screenshots in Excel. Track every deposit, auto-remind every member, and collect trip funds right inside Telegram — in Khmer & English.**

[![Live Interactive Demo](https://img.shields.io/badge/Live%20Demo-Try%20Now%20(No%20Login)-2563eb?style=for-the-badge&logo=googlechrome&logoColor=white)](https://terminators-s.github.io/nsptripplannerbot/)
[![Telegram Mini App](https://img.shields.io/badge/Platform-Telegram%20Bot%20%2B%20Mini%20App-0088cc?style=for-the-badge&logo=telegram&logoColor=white)](https://terminators-s.github.io/nsptripplannerbot/)
[![Languages](https://img.shields.io/badge/Language-ខ្មែរ%20%7C%20English-10b981?style=for-the-badge)](https://terminators-s.github.io/nsptripplannerbot/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

> **Want this for your class, club, or team?** [Request Access](../../issues/new?template=request_access.md) · [Explore Interactive Demo](https://terminators-s.github.io/nsptripplannerbot/)

</div>

---

> [!NOTE]
> This public repository is the **official product showcase, feature tour, and interactive demo**. All backend, bot, and companion relay **source code remains private**.

---

## Why Teams Switch to NSPTripPlannerBot

Collecting money for a class trip or team retreat usually breaks down across messy spreadsheets, buried bank screenshots, forgotten follow-ups, and awkward group spam.

**NSPTripPlannerBot replaces all of that with one calm, fintech-grade experience inside Telegram:**

| Before (Manual Tracking) | With NSPTripPlannerBot |
|---|---|
| Screenshots lost in group chat | **Automatic bank receipt capture** with duplicate protection |
| "Wait, how much do I owe today?" | **Instant *My Recap*** card — Due Today, This Week, Goal Left & live **Done ✓** badge |
| Awkward manual pings & spam | **Clean mention-only `/remind`** + live animated SMTP email progress bar |
| Broken Excel totals & split sheets | **One authoritative ledger** powering Overview, Weekly Sheet, Ranking & CSV |
| Sharing passwords with co-admins | **Unlimited multi-admin RBAC** (Owners & Treasurers) secured by Telegram identity |
| One bot hardcoded to one group | **True multi-workspace isolation** — every class or team gets its own private space |

---

## Standout Features That Make It Impressive

### 💎 Fintech-Grade Member Experience
- **Personal *My Recap* Hero Card** — circular SVG goal progress ring, **Due Today / This Week / Goal Left**, and instant status badges (*Goal Done*, *Today Done*, *Rest Day*, *Paid · Arrears*, *Not Paid Today*).
- **7-Day Record Strip (`M T W T F S S`)** — clearly highlights which days count toward the weekly target vs. rest days, synced to Cambodia time (UTC+7).
- **In-App Payment QR Modal** — members tap **Show Payment QR** right inside the Mini App instead of hunting for old photos in chat.
- **Khmer-First (`ខ្មែរ`) & English** — crisp `Noto Sans Khmer` typography with a 1-tap language toggle.
- **Auto Light & Dark Theme** — syncs seamlessly with each user's device and Telegram theme, with manual Light/Dark override.
- **Native iOS Smooth Scrolling** — vertical swipe-to-close protection keeps scrolling inside the sticky Weekly Sheet effortless on iPhone.

### ⚡ Automation Built for Real Groups
- **Smart Auto-Detection & 1-Tap Group Picker** — choose your Telegram group from an auto-synced dropdown showing member count and **`@PayWayByABA_bot` detection** (no typing `-100...` IDs).
- **One Session, Every Group** — pair once via encrypted self-service onboarding (with immediate credential scrubbing and one-tap disconnect & wipe); adding the bot to another group auto-detects your existing session.
- **Auto-Sync Members — Inside or Outside the Group** — syncs group members with 1-tap **Import All**; even members added manually by `@username` or ID auto-link the moment they tap `/start`.
- **Clean Mention-Only `/remind` + Live Progress Animation** — pings only unpaid members in-group with a single **Open Mini App to Check & Pay** button while updating a live SMTP progress bar (`📤 → 📨 → ✉️ → 📬 · 0% → 100%`) in place.
- **Custom Schedule & Record Days** — pick `Every day`, `Mon–Fri`, `Weekends`, or custom days; set automatic Cambodia-time reminder days & hours.
- **Beautiful HTML Email Reminders** — Gmail- & Outlook-tested responsive cards featuring a live progress bar, 2×2 stat grid, CTA button, and inline QR code.

### 🛡️ Enterprise-Ready Admin Hub
- **Visual 2-Column Admin Dashboard** — compact live relay status bar, 2×2 Quick Actions (*Send Remind*, *Sync Members*, *Check Missed*, *Add Payment*), and live alert badges (`+N new`, `N unm`, `AUTO`, `N fail`).
- **Unlimited Multi-Admin Roles** — assign Owners & Treasurers directly from existing members with inline 1-tap dropdowns.
- **Expandable Payment Audit Trail** — tap any payment to inspect original currency, USD equivalent, bank, source, reference ID (1-tap copy), remark, and void/restore history.
- **Privacy by Default** — non-admins never see other members' emails, phone numbers, bank accounts, or admin controls.
- **Dynamic Zero-Downtime Settings** — adjust thresholds (USD/KHR), exchange rates, templates, languages, and celebration messages live with no restarts.

---

## How It Works

```mermaid
flowchart LR
  M["Class / Team Members"] -->|"Mini App (KM / EN · Light / Dark)"| C["Serverless Bot & Cloud DB"]
  A["Trip Owners & Treasurers"] -->|"Visual Admin Hub & RBAC"| C
  C -->|"Live Single Ledger"| V["My Recap · Sheet · Ranking · Payments · QR"]
  P["Bank Bot Alerts (optional)"] -->|"Encrypted Companion Relay"| C
  C -->|"Outbox + Live Progress Bar"| E["Styled HTML Email Delivery"]
```

Deep dive: [ARCHITECTURE.md](ARCHITECTURE.md) · [METHODOLOGY.md](METHODOLOGY.md) · [FEATURES.md](FEATURES.md) · [CHANGELOG.md](CHANGELOG.md)

---

## Try the Interactive Demo

No install, no login, 100% browser-local sample data:

**[👉 Launch Interactive Demo](https://terminators-s.github.io/nsptripplannerbot/)**

Test every view — **Overview**, **Weekly Sheet**, **Leaderboard**, **Payments**, and **Admin** (create a trip, add members, record/assign payments, preview reminders, tweak settings).

---

## Get Access for Your Group

- **Want to run your class or team trip on NSPTripPlannerBot?** Open a [Request Access issue](../../issues/new?template=request_access.md).
- **Ideas or feedback?** Submit a [Feature Request](../../issues/new?template=feature_request.md) or [Bug Report](../../issues/new?template=bug_report.md).

---

## License & Disclaimers

- **MIT License (Showcase & Demo)** — showcase docs, architecture diagrams, and interactive demo are licensed under [MIT](LICENSE); production backend/bot source remains private ([TERMS.md](TERMS.md), [PRIVACY.md](PRIVACY.md)).
- **No Custody of Funds** — NSPTripPlannerBot is strictly a tracking, reconciliation, and reminder platform. It never holds, receives, or transfers money.
- **Independent Product** — Not affiliated with or endorsed by Telegram or ABA Bank. All trademarks belong to their respective owners.
