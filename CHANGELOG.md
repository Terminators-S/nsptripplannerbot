# Changelog

All notable public updates to **NSPTripPlannerBot**.

## v1.1.0 — 2026-12-19
- Added **multi-workspace enterprise isolation** with Owner / Treasurer / Member RBAC, immutable audit trail, guided onboarding, live 7-step setup checklist, and safe workspace undo/delete.
- Added **configurable group messages & behavior** (English / Khmer / bilingual, reply routing, quiet mode, auto-delete timers, custom HTML templates, and direct Mini App launchers in groups).
- Added **payment QR image upload** (Mini App & `/setqr`) automatically attached to Telegram reminder alerts and SMTP reminder emails, with automatic outbox cleanup after delivery.
- Added **Delivery Tracking** directly inside **Admin → Reminders** (sent/pending/failed emails, Telegram `@mention` dispatch log, and Retry Failed).
- Added **optional self-service Telethon Session Pairing** (phone → OTP → optional 2FA, scrubbed auth payloads, encrypted at rest on companion relay, per-workspace isolation & identity sync, one-tap Disconnect & Wipe).
- Added automatic verified profile sync when members launch the Mini App.

## v1.0.0 — 2026-12-19
- Launched standalone hybrid serverless Telegram bot & Mini App.
- Added multi-trip campaign lifecycle (`draft`, `active`, `completed`, `archived`) with roster cloning.
- Added single authoritative ledger with KHR/USD conversion, duplicate protection, and conservative English/Khmer payer matching.
- Added auto-computed Weekly Savings Sheet (`W1..Wn`) with search and UTF-8 CSV export (`/export`).
- Added live Leaderboard with customizable visibility, ranking mode (`$` vs `%`), name mode, and earliest-completion tie-breaker.
- Added dual-channel Reminders (Telegram stable-ID mentions + HTML SMTP outbox with inline QR) and single-member reminders.
- Added full dynamic **Admin → Settings** synced automatically to the companion relay.
- Published this documentation hub and browser-based Interactive Demo.
