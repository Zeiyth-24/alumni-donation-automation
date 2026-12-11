# Portal UI & Companion Protocol Visuals

All UI captures below have sensitive gateway email addresses and bank pocket account numbers replaced with sanitized sandbox placeholders (`sandbox@example.org`, `Bank Jago (5000 0000 0001)`), matching this repository's `Public Repository & Sandbox Notice`.

## 1. Donor Portal (`dist_donatur`) — Step 1: 3-Path Identity Selection

Supports automatic SIAK lookup for registered alumni (`2016–2026`), self-entry for senior alumni (`< 2016`), and express anonymous donations without login friction.

![Donor Portal Step 1: 3-Path Identity Selection](screenshots/01_donor_portal_identity_paths.jpg)

## 2. Admin Treasury Dashboard (`dist_admin`) — Cash Summary & Reconciliation

Provides operational scholarship managers with real-time total collected funds, settled treasury balance (`BSI + Bank Jago`), pending QRIS gateway clearance (`H+1`), `Silent Donor` queue counts, per-faculty leaderboard, and 1-click Google Sheets / Looker Studio sync — without sharing Treasurer bank logins.

![Admin Treasury Dashboard: Cash Summary and Silent Donor Queue](screenshots/02_admin_treasury_dashboard.png)

## 3. Companion QRIS Protocol & Security Visuals

For both non-technical and technical visual walkthroughs of why static QRIS presentation + bank-verified webhooks was chosen over client-side QR payload mutation, see [`Zeiyth-24/qris-dynamic-injection-compliance-adr/docs/VISUAL_GUIDE.md`](https://github.com/Zeiyth-24/qris-dynamic-injection-compliance-adr/blob/main/docs/VISUAL_GUIDE.md).
