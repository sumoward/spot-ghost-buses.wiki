# Spot Ghost Buses — Project Wiki

**Spot Ghost Buses** is a mobile-first, installable web app (PWA) and €0/month Cloudflare Workers + D1 backend for reporting Dublin "ghost buses" — buses shown as due on TFI Live or real-time stop displays that count down and vanish or never arrive.

## Live Links
- **Live App:** [spotghostbuses.com](https://spotghostbuses.com) (`spotghostbuses.ie` redirects 301 → `.com`; Worker URL: `https://spot-ghost-buses.spot-ghost-buses.workers.dev`)
- **Launch Blog Post:** [Why I Built Spot Ghost Buses](https://sumoward.github.io/spot-ghost-buses/docs/building-spot-ghost-buses)
- **App Repository (MIT):** [sumoward/spot-ghost-buses](https://github.com/sumoward/spot-ghost-buses)
- **FOI Evidence Archive (CC BY 4.0):** [sumoward/dublin-ghost-buses](https://github.com/sumoward/dublin-ghost-buses)

## Wiki Pages
- [[AI-Lessons-Learned]] — Multi-agent build lessons, real-device catches, and architecture notes

## Architecture Summary
- **Frontend (PWA):** Minimal 2-field home screen (**Bus route** + optional **Stop** + **GPS** toggle + **Ghost bus spotted** button with automatic timestamp, stormy lightning feedback, and 10-second Undo). Styled in a uniform **Dublin RTPI Amber LED** theme over stormy grey-blue artwork, centered inside a portrait frame on desktop.
- **Backend:** Single Cloudflare Worker (`src/worker.js`) serving static PWA assets (`public/`) and REST API (`/api/*`), backed by Cloudflare D1 (SQLite, Western Europe) with **5,952 Greater Dublin NTA/TFI GTFS stops** and **778 routes** loaded.
- **Offline & Privacy:** Local offline outbox with idempotent client UUIDs, network-first HTML/CSS/JS caching (`sw.js`), no user accounts or tracking cookies, optional ~100 m coarse GPS rounding, salted SHA-256 IP hashing, daily 90-day purge cron for unapproved rows, and `/admin.html` moderation console behind Cloudflare Access + `ADMIN_TOKEN`.
- **Open Data & Docs:** [API Contract](https://github.com/sumoward/spot-ghost-buses/blob/main/docs/API-CONTRACT.md) · [GTFS Import Guide](https://github.com/sumoward/spot-ghost-buses/blob/main/docs/GTFS-IMPORT.md) · [Privacy & GDPR](https://github.com/sumoward/spot-ghost-buses/blob/main/docs/PRIVACY.md) · [Build Spec](https://github.com/sumoward/spot-ghost-buses/blob/main/docs/BUILD-SPEC.md)
