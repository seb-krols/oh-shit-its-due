# Oh Shit It's Due

> The Canvas reminder app that actually panics with you.

<div align="center">
  <!-- HERO: Replace with screenshot of the dashboard -->
  <img src="https://github.com/user-attachments/assets/ffd93e6b-3e39-49c9-9551-7f1707338f4a" width="80%" alt="Oh Shit It's Due Dashboard" />
</div>

<div align="center">

[![Status](https://img.shields.io/badge/Status-In%20Development-orange)]()
[![PWA](https://img.shields.io/badge/PWA-Installable-4F46E5?logo=pwa)]()

</div>

---

## The Problem

Canvas sends reminders. Technically. But they're either too early to matter or arrive when it's already too late. There's no escalation, no urgency calibration, no "you have 6 hours and you haven't started" moment of panic that actually gets you moving.

This app is that moment.

---

## What It Does

Oh Shit It's Due connects to your university's Canvas LMS via API token and sends smart, escalating push notifications as assignment deadlines approach — even when the app is closed. Three configurable panic levels, each with its own timing, title, and message. Calm at 48 hours. Concerned at 24. Full alarm at 6.

It installs as a PWA on Android, iOS, or desktop — no app store, just a link.

---

## How It Works

1. **Connect** — Enter your Canvas API token. It's stored server-side and never exposed client-side — all Canvas communication happens through edge functions.
2. **Sync** — The app pulls all assignments due within 15 days across your active courses, with pagination and throttling to respect Canvas API rate limits.
3. **Configure** — Set your three panic levels: timing, custom title, custom message. Enable or disable each level independently to avoid notification fatigue.
4. **Install** — Add to your home screen as a PWA. Push notifications arrive even when the app isn't open.
5. **Manage** — Hide irrelevant courses, assign custom colours, rename courses. Keep the dashboard clean.

---

## The Panic System

| Level | Default Timing | Vibe |
|---|---|---|
| Level 1 | 48 hours out | "Heads up, you have something due" |
| Level 2 | 24 hours out | "You should probably start this" |
| Level 3 | 6 hours out | "OH SHIT IT'S DUE" |

All three levels are fully configurable — timing, title, and message. Each can be toggled independently.

---

## Architecture

**Frontend** — React 18 + TypeScript + Vite, styled with Tailwind and shadcn/ui. TanStack React Query for server state, React Router v6 for navigation, React Context for auth and theme. System-aware dark/light theme with persistent preference.

**Backend** — Supabase (Lovable Cloud): PostgreSQL with full Row Level Security, Edge Functions for all Canvas API communication, and VAPID web push notification delivery. A scheduled edge function runs periodically to evaluate upcoming deadlines and fire the appropriate panic-level notification.

**Security** — Canvas API tokens are stored server-side and retrieved only inside edge functions via security-definer database RPC calls. Tokens are never sent to or accessible from the client.

**PWA** — Service Worker handles offline capability and push notification receipt. Installable on Android, iOS, and desktop without an app store.

```
Browser / Installed PWA
        │
        ├── Dashboard (assignments, courses, panic badges)
        ├── Settings (panic levels, timing, messages)
        └── Service Worker (push notification receipt, offline)
                │
                ▼
        Supabase Edge Functions
          ├── Canvas API sync (assignments, courses)
          ├── Token verification (server-side only)
          ├── Push notification delivery (VAPID)
          └── Scheduled deadline checker
                │
                ▼
        Supabase PostgreSQL (RLS)
          ├── users
          ├── assignments
          ├── courses
          └── notification_settings
```

---

## Tech Stack

| Layer | Tools |
|---|---|
| Frontend | React 18, TypeScript, Vite |
| Styling | Tailwind CSS, shadcn/ui |
| State | TanStack React Query, React Context |
| Routing | React Router v6 |
| Backend | Supabase (PostgreSQL, Edge Functions, Auth, RLS) |
| Notifications | Web Push API (VAPID), Service Worker |
| Platform | PWA — installable on Android, iOS, desktop |

---

## Features

- **Canvas LMS integration** — connects via API token, syncs courses and assignments automatically
- **3-level panic notifications** — escalating urgency as deadlines approach, fully configurable
- **Push notifications** — delivered via VAPID web push, works when app is closed
- **Secure token handling** — Canvas tokens never exposed client-side, all API calls via edge functions
- **Course management** — hide courses, assign custom colours, rename
- **Smart sync** — assignments due within 15 days, paginated and throttled
- **PWA** — installable on any device, offline support via Service Worker
- **Per-level controls** — enable/disable each panic level independently
- **In-app feedback** — rate-limited feedback form (5/hour) with categories
- **Dark/light theme** — system-aware with persistent preference

---

## Status

Personal use and testing. Not yet public. Roadmap includes calendar view and grade tracking before a wider release.

---

## This is a Showcase

This is a public showcase of a private project. Source code is kept private while the app is in development.

Interested in collaborating or want early access? Reach out.

---

## Contact

**Sebastian Krols**
[github.com/seb-krols](https://github.com/seb-krols) · [LinkedIn](https://www.linkedin.com/in/sebastians-krols/)

---

*© 2026 Sebastian Krols. All rights reserved.*
