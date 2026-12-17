# Capital Automotive & Transmission: demo site

Demo website concept for **Capital Automotive and Transmission**, 925A US-183, Liberty Hill, TX 78642, (512) 554-3316. Google: 4.8 from 145 reviews. No website (Google shows "Add website"), checked 2026-12-17.

## Pain points it answers
- Transmission jobs are high-ticket and people compare shops online, but there was nothing to compare: a **transmission quote form** with symptom checkboxes, plus a 4-step "how a transmission job works" section.
- Reviews say the quote beat another shop's: that's the hero message ("call Rachel for a straight quote").
- No services list or warranty info anywhere: services grid and warranty step.

## Look
"Spec sheet": Saira at its widest for headlines, IBM Plex Sans + Plex Mono labels. Steel white, graphite, transmission-fluid red. Real shop photos from the public Google Maps listing (rebuilt transmission, teardown, torque converter, shop floor, storefront). Swap for the owner's own or get permission before launch.

## To confirm (marked * on the site)
- "7+ years" and "5 service bays" (counted from photos).
- Nationwide warranty terms (seen on the shop's banner).
- Brakes & suspension offered; same-day callback; "near the SH 29 crossroads" landmark.

## Built in
- **Live open/closed status** and today highlighted in the hours table, computed in Central Time. The owner edits one file: `data/hours.json` (holidays and a banner notice go there too).
- **Motion:** staggered scroll reveals and count-up numbers, all switched off under `prefers-reduced-motion`.
- **Accessibility:** semantic landmarks, skip link, keyboard menu (Escape closes), labelled form with inline errors, AA contrast. axe-core scan: 0 violations on desktop and mobile.
- **Security:** strict Content-Security-Policy (no inline script/style, no third-party hosts), self-hosted fonts (OFL licenses in `assets/fonts/`), headers in `_headers` (Netlify/Cloudflare) and `vercel.json`. The form has a honeypot and client-side checks; it is demo-only and sends nothing. Wire it to a real endpoint and validate on the server before launch.

Plain HTML, CSS and JS, no build step. Preview with `python3 -m http.server` and open http://localhost:8000.
