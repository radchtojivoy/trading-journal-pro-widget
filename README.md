# Session Pulse · Trading Journal pro edition

A live market-sessions widget built for the **Trading Journal pro edition** Notion template by Solve Kit Store.

**Live:** https://radchtojivoy.github.io/trading-journal-pro-widget/

## What it shows
- Sydney, Tokyo, London, New York (forex) and NYSE cash hours on one 24-hour timeline, with a live "now" marker
- Open / closed status and a countdown for every session
- Session overlaps, the current ICT kill zone and a 5-step market activity meter
- New York time and your own time side by side; switch the timeline between NY time and your time, 12h or 24h
- Forex weekend handling (closed Friday 17:00 → Sunday 17:00 New York time), daylight saving handled automatically

## Embed in Notion
Type `/embed`, paste the link above and stretch the block to about 620 px tall on desktop (it reflows to a two-column layout on phones).

Optional URL settings: `?tz=local` (timeline in your time) and `?h=12` (12-hour clock).

## Files
- `index.html` — the widget (no build step, no tracking, no external requests)
- `fonts/` — Unbounded, Schibsted Grotesk, Martian Mono (SIL Open Font License)
- `assets/` — icons and headers used by the Notion template

Market holidays are not included.
