# Engineering Methodology

This document outlines the design methodology and operational safeguards behind **NSPTripPlannerBot**.

---

## 1. Single Authoritative Ledger (Zero Split-Brain)
Group savings trackers typically fail when totals in chat reminders drift away from Excel sheets or web dashboards.
- Every verified deposit, manual entry, and void/restore action writes to **one relational ledger**.
- **My Recap**, **Weekly Sheet (`W1..Wn`)**, **Leaderboard**, **Reminders**, and **CSV exports** are computed dynamically from that single source of truth — totals can never diverge.

## 2. Idempotent Receipt Capture & Conservative Matching
- Bank alert capture keys every transaction by its immutable **Transaction ID**, preventing double-counting across catch-up scans or network retries.
- **Conservative Bilingual Matching:** English and Khmer payer names are matched strictly; ambiguous transfers never guess a member and instead route to the **Unmatched Queue** for 1-tap Treasurer assignment.

## 3. Multi-Workspace Isolation & Stable Identity Mentions
- Each class, club, or team operates in an isolated workspace with explicit **Owner / Treasurer / Member** roles enforced via platform-verified Telegram user identity.
- Group reminders use `tg://user?id=...` mentions so notifications remain intact even if a member changes their `@username`.

## 4. Self-Service Encrypted Companion Pairing
- When a workspace opts into automatic bank-bot receipt capture, Telethon pairing runs over a short-lived scrubbed command queue: credentials are wiped immediately after session creation, sessions are encrypted at rest, scoped strictly to one workspace group, and disconnectable in one tap.
