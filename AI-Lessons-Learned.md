# AI & Multi-Agent Build — Lessons Learned

Spot Ghost Buses was designed, built, hardened, and deployed in a single day (21 December 2026) using multiple cooperating AI agents (**Muse**, **Devin / Paul**, **Antigravity**, and a local **Pi Swarm** running `basalt/qwen4`) coordinated by Brian Ward through a shared append-only Google Drive handoff folder.

## What Worked Well

1. **Append-only shared handoffs (`AI / 01 - Handoffs`)**
   - Every agent wrote its own dated handover file with exact commit SHAs, verified vs. `UNVERIFIED` checks, and explicit owner gates (no buying, merging, or publishing without Brian's approval).
   - Keeping secrets strictly out of Drive, chat, and git (only in Cloudflare Secrets and Brian's own vault) made multi-agent handoffs safe.
2. **Disjoint file ownership for parallel work**
   - The local Pi Swarm (`basalt/qwen4`) landed clean, conflict-free PRs (`#4` PWA asset tests, `#5` GTFS guide, `#6` `/privacy.html`, `#7` `/dashboard.html` + `API-CONTRACT.md`) in parallel while live UI polish and Cloudflare deployment ran on `main`.
3. **Single-Worker architecture (€0/month)**
   - Serving static PWA assets and `/api/*` from one Cloudflare Worker with a D1 binding eliminated CORS issues, cut deployment to one command (`npm run deploy`), and kept expected running cost at €0/month.

## Real Bugs Caught by Code Review & Live Device Testing

Green CI (24/24 unit/worker tests) was necessary but **not** sufficient. Real-world review and phone/desktop testing caught issues that unit tests missed:

1. **GTFS scaling (`LIMIT 2000` vs. 5,952 Dublin stops):** The initial stop lookup loaded `SELECT ... FROM stops LIMIT 2000` into Worker memory, which would have silently dropped ~66% of Greater Dublin stops. Replacing it with indexed SQL (`LIKE` + lat/lon bounding box) and streaming NTA's 540 MB `stop_times.txt` via `readline` imported all **5,952 stops + 778 routes** into D1 in 135 ms (1.22 MB).
2. **Worker CPU hotspot in `/api/stats`:** Instantiating `new Intl.DateTimeFormat('en-IE', { timeZone: 'Europe/Dublin' })` inside a 10,000-row loop risked hitting Cloudflare's 10 ms free-tier CPU limit. Hoisting the formatter to module scope and adding `Cache-Control: public, max-age=30` resolved it.
3. **Turnstile iframe reparenting:** Moving `#turnstile-container` between DOM trees when opening/closing the Menu drawer causes browsers to reload and break the Turnstile iframe. Mounting it in one fixed bar outside both views fixed it.
4. **Service Worker staleness:** Stale-while-revalidate on HTML/CSS/JS meant users had to refresh twice after a deploy to see layout changes. Switching HTML/CSS/JS to **network-first with cache fallback** (keeping cache-first for `/assets/*`) made updates appear immediately while preserving offline stop reporting.
5. **Portrait 9:16 artwork on desktop:** `background-size: cover` zoomed and cropped the vertical family stencil behind the inputs on wide monitors. Framing the app inside a centered `440px` portrait container on desktop preserved the exact phone aesthetic cleanly.
6. **GPS UX:** Auto-populating the stop field from coarse GPS risked selecting the wrong stop across the road. Turning GPS into a clean, explicit on/off toggle with an amber pin indicator kept user input authoritative.

## Data Honesty Rule

- Historical FOI records live exclusively in [sumoward/dublin-ghost-buses](https://github.com/sumoward/dublin-ghost-buses).
- Community sightings from Spot Ghost Buses are always labelled as **community-submitted reports**, never official NTA cancellation statistics.
