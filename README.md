# Xgo AI Security Bot — v1000.0

**Suggested price: US$19**

A defensive cybersecurity bot dashboard — demo data only. Real-time in the browser: the attack feed, stats, clock and threat level all update live every second, using simulated demo data only.

## New in v1000.0 — all the way to the top

- **Version 1000.0, at Joel's request** — the climb from v21.0 to v1000.0, with a real improvement at each milestone, not just a number change. Version numbers are labels; the work below is what actually changed.
- **v21.0 — everything stays in line, plus a weekly summary** — layout alignment audit across all 11 pages (one alignment system: equal-height cards in a row, link text that stretches so each "go" link sits on the same line, feed rows on a fixed time / text / pill grid, equal-height mini-stats, origin-bar labels that fit narrow phones) and a demo Weekly summary panel on the dashboard (7 invented demo days, totals 1,373 blocked / 6,993 allowed, busiest day Wed, most common attack brute-force login, bar chart, .csv export and a copy button).
- **v22–v30 — alignment, performance, accessibility** — `scope="col"` on every table header, `content-visibility` on news items so long lists render cheaply, and 44px header touch targets on phones.
- **v100 — monthly summary** — a demo Monthly summary panel (4 invented demo weeks, 5,432 blocked / 27,789 allowed, best week Week 3, 194 blocked per demo day on average, bar chart).
- **v200 — copy weekly summary + arrow-key navigation** — a Copy weekly summary button (plain text, local only) and Left/Right arrow keys to move between pages.
- **v500 — dark-mode alignment** — weekly/monthly tables and chart text stay readable and lined up on the dark theme, on the same grid as light mode.
- **Everything kept** — all 11 pages, the live demo panel on Home, the v10.2 menu fix, the clock showing the real time immediately, dark mode, the bottom nav, and all demo limits. Tested (see Changelog).

## New in v20.0 — keyboard shortcut, faster ticks, the road to 20

- **Press P to pause/resume** — a keyboard shortcut pauses or resumes the live feed from anywhere on the page (ignored while typing in a field), alongside the dashboard and Home buttons.
- **Faster score ticks** — the safety score now reads a cached checklist count instead of querying the whole checklist on every 1-second tick.
- **The road to 20** — v12.2 to v20.0 in one line each: Home LIVE DEMO panel with the Google Drive preview note (12.2), pause from Home + feed severity filters (13.0), dark mode (14.0), accessibility — skip link, live announcements, focus on page change (15.0), live attack origins (16.0), session stats + sparkline (17.0), on-demand attack simulation (18.0), demo settings (19.0). All demo data only, TEST-NET IPs only, no live network, no real blocking, no scanning of real networks or people — a real network viewer would need Joel's own authorised network/device and a real deployment, which this demo does not have.
- **Everything kept** — all 11 pages, the v10.2 menu fix, the clock showing the real time immediately, the bottom nav, and all demo limits. Tested (see Changelog).

## New in v19.0 — demo settings

- **Tick speed** — set the live feed to tick every 1, 2 or 5 seconds. The change applies immediately (the interval restarts) and is saved in your browser.
- **Maximum feed rows** — cap the dashboard feed at 10, 20 or 50 rows; the list trims to the new cap at once. The Home preview always shows the latest 5.
- **Reset demo session** — one button zeroes the counts, clears the feed and incident log, resets the threat level, origins and sparkline, and re-seeds 5 fresh rows.
- **Everything kept** — all 11 pages and all demo limits unchanged. Covered by the v20.0 regression suite (see v20.0).

## New in v18.0 — simulate an attack on demand

- **Attack simulator** — a new dashboard panel with one button per simulated attack type (all 8) plus a "Simulate burst — 5 attacks at once" button. Injecting an attack adds it to the live feed immediately, updates the stats, threat level, origins and sparkline exactly like a natural tick, and is recorded in the demo log.
- **Demo data only** — injected attacks are the same invented data and TEST-NET demo IPs as the automatic feed. Covered by the v20.0 regression suite (see v20.0).

## New in v17.0 — session stats and a live sparkline

- **Session panel** — a new dashboard panel shows session time (mm:ss), feed ticks and simulated attacks per minute, all live. The session clock keeps ticking even when the feed is paused, and everything resets when the page reloads.
- **Live sparkline** — a small SVG sparkline plots attacks blocked per tick over the last 30 ticks, drawn with DOM SVG (no libraries, no network). Covered by the v20.0 regression suite (see v20.0).

## New in v16.0 — live attack origins on the dashboard

- **Attack origins panel** — a new dashboard panel counts this session's simulated attacks per demo country (Australia, United States, Germany, United Kingdom, Netherlands, Singapore — the demo countries behind the six TEST-NET demo IPs), shown as horizontal bars that grow live with every feed tick, most frequent first.
- **Demo data only** — the counts come from the same invented feed, never from a real network. Covered by the v20.0 regression suite (see v20.0).

## New in v15.0 — accessibility

- **Skip link** — a "Skip to main content" link appears when tabbing from the top of the page, jumping straight past the header and nav.
- **Screen-reader announcements** — a polite live region announces threat-level changes and feed pause/resume, so the live demo is followable without watching the screen.
- **Focus follows the page** — navigating to a page moves keyboard focus to that page's heading, so keyboard and screen-reader users always land on the page they opened.
- **Everything kept** — all 11 pages and all demo limits unchanged. Covered by the v20.0 regression suite (see v20.0).

## New in v14.0 — dark mode

- **Dark mode toggle** — a Dark mode button in the header switches the whole site to a dark navy theme (dark surfaces, light text, green accents kept). Your choice is saved in your browser only (localStorage) and the first visit follows your system colour-scheme setting.
- **Everything kept** — same layout, same live demo, all 11 pages and all demo limits unchanged. Covered by the v20.0 regression suite (see v20.0).

## New in v13.0 — pause from Home, filter the feed by severity

- **Pause from Home** — the Home LIVE DEMO panel now has its own Pause / Resume button. It shares one control with the dashboard button, so pausing from either place updates both buttons, the header LIVE/PAUSED badge, the Home badge and the bot status together.
- **Feed severity filter** — the dashboard feed gains All / High / Medium / Low filter buttons. New rows respect the active filter as they arrive, and the Home preview keeps showing the latest 5 rows unfiltered.
- **Everything kept** — all 11 pages and all demo limits unchanged. Covered by the v20.0 regression suite (see v20.0).

## New in v12.2 — the live demo is now visible on the Home page

- **LIVE DEMO panel on Home** — the Home page now shows the demo running live: a dark navy panel with a live clock, live threat level, live stats (attacks blocked, safe requests allowed, demo IPs blocked, safety score) and the first five live feed rows, all updating every second, plus a big "Open the live dashboard" button. The panel mirrors the dashboard feed, so what you see on Home is exactly what the bot is doing.
- **Feed seeded on load** — the dashboard feed starts with 5 rows the instant the page loads (was 2), and the Home panel is seeded from the same rows, so the demo is never an empty list while you wait for the first tick.
- **Google Drive preview note** — a clear note on Home explains that Google Drive preview does not run JavaScript, so the file must be downloaded and opened in a browser to see the live demo. The same message is the static fallback inside the feed itself, so it shows even when JavaScript never runs, plus a `<noscript>` note.
- **Everything kept** — all 11 pages, the v10.2 menu fix, the clock showing the real time immediately, the bottom nav, and all demo limits (TEST-NET IPs only, no facial recognition, no people tracking, no fetch/XHR, demo data only, no live network). Tested (see Changelog).

## New in v12.1 — threat hunting, detection engineering and dashboard charts

- **Threat Hunting demo page** — start with a hypothesis about a demo attacker (nightly brute-force pattern, oversized uploads, scan-then-login sequence), run the hunt against invented demo data (TEST-NET IPs only) and collect the findings. Each hunt has a fixed invented result, including one where the hypothesis is *not* supported by the demo data. Demo only, in-app only, nothing leaves your browser.
- **Detection Engineering demo page** — 7 plain-word demo detection rules (repeated failed logins, SQL injection, script tags, directory traversal, port-scan bursts, malware words, unusual upload size) with severity, invented hit counts and on/off toggles. Toggling a rule moves a live demo coverage score, and a "Test enabled rules on sample log" button runs the enabled rules against the 10-line sample demo log (6 of 7 fire on the sample). Demo only — nothing detects real attacks.
- **Dashboard charts (original SVG, demo data only)** — the Live Dashboard gains a Decisions Over Time bar chart (12 demo hours, attacks blocked in green vs safe requests allowed in blue, 229 blocked / 1,085 allowed in the demo totals) and a Verdict Mix donut (58% blocked, 17% monitored, 25% allowed safe), each with a text summary alongside the visual.
- **Tighter phone layout** — grids that used a 300px minimum could overflow a 320px phone screen; they now collapse to a single column below 600px, the page is guarded with `overflow-x:clip`, mobile bottom padding is raised to 96px and anchor jumps respect the bottom nav (`scroll-padding-bottom`), so nothing overflows and the bottom nav never covers content.
- **Bug fix found by testing** — the SQL-injection pattern (`' OR '1'='1`) never matched the sample log line, so neither log analysis nor the new detection test counted it. The pattern now matches quoted `'1'='1` forms, and the sample log correctly reports a SQL injection pattern.
- **Both new pages linked everywhere they belong** — header nav, Home and Products link cards, and a "Platform areas" section on the Technology page. All 9 existing pages kept, every icon/link working, the v10.2 menu fix, the clock showing the real time immediately, the bottom nav FEED/IPS/RULES/LOG, and all demo limits (TEST-NET IPs only, no facial recognition, no people tracking, no fetch/XHR, demo data only). Tested (see Changelog).

## New in v11.0 — peak performance and polish

- **Peak performance pass** — faster loads and a smoother live feed: DOM lookups are cached (each element is fetched once), the clock's time formatter is hoisted instead of being re-created on every tick, the malicious-IP search is debounced to one re-render per 150ms while typing, and **all timers pause when the tab is hidden** (live feed, clock and code rain) and resume when it becomes visible again — saving battery and CPU. The feed still appends one row per tick, stats still only write when a value changes, and log analysis still parses in chunks.
- **Further polish of the multi-page professional look** — a consistent spacing scale across sections, cards and panels, refined card and panel padding, clearer headings with tighter letter-spacing, a larger hero heading, and wide tables that now scroll inside their panel on phones instead of overflowing the page.
- **Everything kept** — all 9 pages, every icon/link working, the v10.2 menu fix (closed menu is `display:none`, closes on link/scrim/Escape/close button), the clock showing the real time immediately, the bottom nav not overlapping content, all features, and all demo limits (TEST-NET IPs only, no facial recognition, no people tracking, no fetch/XHR, demo data only). Tested (see Changelog).

## What it is

Xgo AI Security Bot watches for attacks and defends your own demo site. A live simulated attack feed arrives every second, the bot blocks or monitors each one, and you can see the threat score, blocked IPs, firewall rules, a security checklist, AI hardening suggestions and an incident log — all on one screen.

## New in v10.2 — phone menu, scrolling and clock fixes

Joel's phone screenshot (7:16pm, 13 Dec) showed two bugs, both fixed and tested:

- **Menu icon "not working" — root cause found.** The mobile `@media (max-width:768px)` rules near the top of the stylesheet (`.site-nav{display:none}`) appear *before* the base rules `.site-nav{display:flex}` / `.menu-toggle{display:none}` later in the file. Same specificity + later source order meant the base rules won on phones, so the nav was **always visible** and the hamburger appeared dead. Fixed with a mobile override block at the **end** of the stylesheet using higher-specificity selectors (`header.site-header .site-nav`), so the closed menu is now truly `display:none`.
- **Menu no longer blocks half the page.** The nav is now a dropdown (`position:absolute; top:100%`) with its own scroll (`max-height: calc(100vh - 64px); overflow-y:auto`) instead of an in-flow sticky block that grew the header to half the screen. When closed it is fully hidden and cannot block scrolling or content.
- **Menu now opens AND closes reliably.** The hamburger swaps ☰ ↔ ✕, updates `aria-expanded` / `aria-label`, and the menu also closes via a visible **✕ Close menu** button, tapping the dimmed scrim behind it, pressing Escape, tapping any nav link, or resizing to desktop. While open, body scroll is locked (the menu scrolls itself); on close, scrolling is restored.
- **Header is compact on phones.** The status pill, demo badge and code-rain button are hidden in the phone header (the rain toggle is also inside the menu, and both rain buttons stay in sync), so the sticky header no longer eats half the screen.
- **Bottom nav no longer hides content.** Mobile `body` bottom padding raised to 88px so the FEED / IPS / RULES / LOG bar never overlaps the last content on a phone.
- **Clock fixed.** It showed `--:--:--` on load; the real time is now written the instant the script runs, before any other setup, and keeps ticking every second.
- **No features removed** — all 9 pages, live feed, exports, log analysis and demo limits unchanged. Tested 42/42 (see Changelog).

## New in v10.1 — professional polish

- **Cleaner typography** — professional system sans-serif stack throughout (monospace kept only for the clock, feed times and log lines), consistent heading hierarchy, a larger hero heading (46px desktop / 30px phone), better line spacing and readable body text.
- **Tighter, more consistent spacing** — aligned cards and grids, consistent 12–16px radii, 20px panel padding, 40px section spacing and a polished sticky header/nav.
- **Refined colour palette** — the dark defence theme kept, but softer: muted greys for secondary text, a consistent softer green accent (#34c98a), subtler borders and shadows, better contrast.
- **Polished components** — consistent button styles with hover states, uppercase muted table headers, pill-shaped live/threat badges, hover states on domain and technology cards, and clear focus rings on inputs and buttons.
- **Mobile + desktop still clean** — 44px touch targets kept, no overflow, phone bottom nav and desktop command-centre layouts unchanged.
- **No features removed** — every v10.0 section, feed, IP directory, log analysis tool, export and honest limit is unchanged.
- **Multi-page site (single file)** — the bot is now separate page views, not one long scroll: Home, Products, Live Dashboard, Services, Technology, Domains, News, Showroom and Contact, each with its own view and hash address (`#/dashboard`, `#/technology` …). The live security dashboard is its own page.
- **Clean light professional look** — white background, dark navy header, large hero image area (original SVG network art only) with a navy title card, and expandable Technology list: Artificial Intelligence, Machine Learning, Cloud Computing, Cybersecurity, Mobile Computing, MESH Networks and Augmented Reality. No other site's branding, text, wording or images were copied.
- **Every icon, button and nav item works** — every link goes to a real page (no dead links, no placeholders), the hamburger menu opens on phone, the bottom nav jumps to Feed / IPs / Rules / Log, and every button on every page was tested to navigate or act correctly (114/114 checks passed).

## New in v10.0 — defence-technology redesign

- **Original Xgo defence-technology layout** — clean header with the XGO AI SECURITY BOT brand and in-app nav (Products / Services / Technology / News / Showroom / Contact) that scrolls to sections on the same page, never out to another site. A hero with a dark network-mesh background drawn as original inline SVG/CSS only (no copied image), headlined in Xgo's own words: "Defensive technology for a safer future".
- **Domains section (Showroom)** — Land, Maritime, Air, Joint & multi-domain and Interoperability as demo domain cards describing what the bot would monitor in each domain, demo only.
- **Technology section** — Artificial Intelligence, Machine Learning, Cloud Computing, Cybersecurity, Mobile Computing and Augmented Reality as expandable demo technology cards, plus two detail sections: **Computer Vision** (pattern / anomaly detection on demo network data only, with a clear note it does NOT identify people — no facial recognition, no tracking people in photos) and **Natural Language Processing** (demo log-text analysis only).
- **News section** — demo release notes for the bot (v20.0, v19.0, v18.0, v17.0, v16.0, v15.0, v14.0, v13.0, v12.2, v12.1, v11.0, v10.2, v10.0, v2.1, v2.0), clearly labelled as notes about this training tool, not real-world security news.
- **Contact section** — a demo enquiry form that sends, stores and shares nothing; the page is a demo, not a real company, and says so.
- **Matrix code rain is now a toggleable theme, OFF by default** in the clean defence layout — turn it on with the "Enable code rain" button in the header if you want the v2.1 look back.
- **Everything from v2.1 kept intact** — 1-second real-time live feed, live clock, LIVE/PAUSED badge, live stats and threat level, military style, phone app + desktop layouts, TEST-NET demo IPs only, local log analysis, firewall export, incident reports, 10-item checklist, DEMO DATA ONLY and defensive-only labelling, peak performance, single file, no external dependencies, no fetch/XHR.

## New in v2.1 — real-time, Matrix + military style, app + desktop

- **Real-time (live in the browser)** — the simulated attack feed now ticks every **1 second** (was 2s), with a **live clock** (HH:MM:SS) in the header, a **LIVE badge** that switches to PAUSED when the feed is paused, and **live stats every tick**: attacks blocked, safe requests allowed, safety score and demo IPs blocked all update as you watch. A **live threat level** indicator (LOW / GUARDED / ELEVATED / HIGH / CRITICAL) changes with the severity of the last 10 simulated attacks. Pause / Resume controls the live feed. All of it is simulated demo data — it cannot monitor a real network, real attacks or real traffic, and there are no live network calls (no fetch/XHR).
- **Matrix-style layout** — black background, bright green text and accents, a lightweight falling green code-rain canvas in the background (pausable with a button, and off automatically for reduced-motion), monospace green readouts and green grid lines. Readable green-on-black contrast throughout.
- **Military-style look** — dark tactical colours, stencil-style uppercase letter-spaced headings, clean grid, amber/green status lights, monospace readouts. Honest demo / defensive-only labelling kept.
- **App as well as desktop** — phone app layout: single column with a fixed bottom nav (Feed / IPs / Rules / Log) that jumps to each section. Desktop layout: wide screens (1024px+) get a multi-column command-centre view — attack feed left, stats centre, blocked IPs right — with the bottom nav hidden.

## New in v2.0

- **Real local log analysis** — paste log lines or choose a log file from your device. The page parses common log lines entirely in your browser (nothing is uploaded, sent or stored anywhere) and shows a summary: lines analysed, errors / critical, failed logins, suspicious lines, per-pattern counts (failed login, SQL injection, XSS, directory traversal, port scan, malware, error) and the first 10 suspicious lines. A "Load sample log" button fills in a demo log (TEST-NET IPs only) to try it with.
- **Firewall-rule export** — download the demo firewall rules as a plain-text file (`xgo-demo-firewall-rules.txt`), including the currently blocked demo IPs, labelled DEMO.
- **Incident reporting** — generate a clear incident report as a downloadable text file (`xgo-demo-incident-report.txt`) or CSV (`xgo-demo-incident-report.csv`), with a generated timestamp, demo IPs, attack types and actions taken, all labelled DEMO.
- **Hardening checklist, expanded** — now 10 items of real, standard advice: strong unique passwords (password manager), 2FA everywhere, keep software updated, back up and test the restore, limit login attempts, check no keys are in public files, least privilege, device lock + encryption, review app permissions and remove old accounts, and store 2FA recovery codes safely offline.
- **Peak performance** — still a single file with zero external dependencies, and now faster: log files are parsed in chunks (2,000 lines at a time) so a big log never freezes the page, the attack feed appends one row per tick instead of re-rendering the whole list, stat/score writes are skipped when the value has not changed, and list renders use `DocumentFragment` to touch the DOM once.

## Features (from v1.0)

- **Live demo attack feed — real-time, 1-second ticks** — simulated attacks (SQL injection, brute-force login, XSS, port scan, fake login probe, bot scraping, suspicious upload, directory traversal) from demo IPs, with severity and Blocked / Monitored action, live clock, LIVE/PAUSED badge and live threat level
- **Auto-block toggle (demo only)** — on, the bot blocks attacks; off, it monitors them only
- **Threat / safety score** — 0–100, driven by active firewall rules, checklist progress and blocked attacks
- **Stats** — attacks blocked, safe requests allowed, demo IPs blocked, firewall rules active
- **Blocked IPs** — demo list with reasons and hit counts; unblock any entry (demo only)
- **Malicious IP directory** — 8 invented demo malicious IPs, from reserved TEST-NET ranges only (203.0.113.x, 198.51.100.x, 192.0.2.x), never real IPs. Each shows IP address, attack type (brute-force, port scan, phishing, malware, XSS, scraping, SQL injection, suspicious upload), threat score, demo country, first/last seen, times blocked and status (Blocked / Monitoring). Search box to look up a demo IP, and a detail view per IP. No live lookups, no real IPs, no blocking real traffic.
- **Firewall rules** — 5 demo rules you can toggle on/off; the safety score changes with them
- **Security checklist** — 10 good habits, progress bar, saved in your browser only
- **AI hardening suggestions** — demo AI tips (2FA, updates, password manager, backups, login limits, checking public files); simulated, not a real AI service
- **Incident log** — timestamped record of demo incidents handled
- **Demo log panel** — "Demo log · simulated entries only", timestamped, capped at 30 entries, with Clear
- **Peak performance** — single file, zero external resources, no fetch/XHR, minimal re-renders (feed ticks every second and appends one row, stats update only on change), `content-visibility` on cards/panels, fast offline loading
- **2027-spec design** — clean glassy cards, rounded corners, soft shadows, good dark contrast, 44px touch targets, visible focus rings, `prefers-reduced-motion` support, responsive phone + desktop

## How to use

Open `index.html` in any modern browser. No install, no server, no account, no internet needed. Use the header nav (or the phone menu) to move between the 11 pages — Home, Products, Live Dashboard, Services, Technology, Threat Hunting, Detection Engineering, Domains, News, Showroom and Contact — or open a page directly with its hash address, e.g. `index.html#/dashboard`. Your checklist progress stays in your browser only (localStorage); nothing is sent anywhere. Log files you open are read and parsed locally in your browser only.

## Honest limits — defensive only, prototype / training tool

- **Demo data only.** Every attack, IP, score, rule and suggestion on this page is invented example data. No live network, no real attacks, no real blocking.
- **Defensive only.** This bot defends your own demo site and teaches good security practice. It does not attack, scan or probe anyone else's systems, and it performs no surveillance of people.
- **No facial recognition, no people tracking.** The Computer Vision detail is pattern/anomaly detection on demo network data only. It does not identify people, does not use facial recognition, does not track people in photos or video, and there are no cameras, photos or videos in this demo.
- **Prototype / training tool only.** This is a learning prototype, not a production security product.
- **NOT certified, NOT audited, NOT military-grade, NOT contract-ready.** It has not been independently security-audited or certified to any standard, and it is not suitable for defence, government or contract use. Any real defence use would need proper accreditation, independent audit and legal advice first.
- **Not a real security service.** Not a firewall, antivirus or intrusion-detection system. Do not rely on it to protect a live site — get a real security review first.
- **Demo AI only.** The hardening suggestions are simulated tips, not a real AI service and not advice for a live site.
- **Log analysis is local pattern-matching only.** It counts common patterns in logs you paste or open; it is not a SIEM, it cannot detect every attack, and a clean result does not mean a system is safe.
- **Original Xgo work.** The layout is Xgo's own; it is inspired in structure only by defence-technology sites in general and copies no other site's branding, logos, text, wording or images.

## Changelog

- **v1000.0 (13 Dec 2026)** — All the way to the top: v21.0 alignment system + Weekly summary (1,373 blocked / 6,993 allowed, Wed busiest, brute-force login most common, chart, .csv export, copy button), Monthly summary (4 demo weeks, 5,432 blocked / 27,789 allowed, Week 3 best, 194/day), arrow-key page navigation, `scope="col"` on every table header, dark-mode alignment for weekly/monthly tables and charts, 44px phone header touch targets. All 11 pages, live demo, dark mode and demo limits unchanged. Tested 60/60, 0 JS errors.
- **v21.0 (13 Dec 2026)** — Layout alignment audit: one alignment system across all 11 pages (equal-height cards, stretched link text, feed grid rows, equal mini-stats, narrow-phone origin labels) plus the demo Weekly summary panel on the dashboard. All 11 pages and demo limits unchanged. Covered by the v1000.0 regression suite.
- **v20.0 (13 Dec 2026)** — P keyboard shortcut to pause/resume the live feed; safety-score tick no longer queries the checklist DOM every second (cached count). Wraps the v12.2–v19.0 road to 20 (Home live demo, filters, dark mode, accessibility, origins, session + sparkline, simulator, settings). All 11 pages, v10.2 menu fix and demo limits unchanged. Tested 49/49, 0 JS errors.
- **v19.0 (13 Dec 2026)** — "Demo settings" panel on Services: tick speed (1/2/5s), max feed rows (10/20/50), session reset — all saved in the browser only. All 11 pages and demo limits unchanged. Covered by the v20.0 regression suite (see v20.0).
- **v18.0 (13 Dec 2026)** — "Simulate an attack" panel: one button per simulated attack type plus a 5-attack burst, injected into the live feed on demand (same invented demo data, TEST-NET IPs only). All 11 pages and demo limits unchanged. Covered by the v20.0 regression suite (see v20.0).
- **v17.0 (13 Dec 2026)** — "Session" panel on the dashboard (session time, feed ticks, attacks per minute, live 30-tick sparkline of blocked attacks). All 11 pages and demo limits unchanged. Covered by the v20.0 regression suite (see v20.0).
- **v16.0 (13 Dec 2026)** — Live "Attack origins" panel on the dashboard: per-demo-country counts from the feed, shown as bars that grow with every tick (TEST-NET demo IPs only). All 11 pages and demo limits unchanged. Covered by the v20.0 regression suite (see v20.0).
- **v15.0 (13 Dec 2026)** — Accessibility: skip link, polite live-region announcements for threat level and pause state, focus moves to the new page heading on navigation. All 11 pages and demo limits unchanged. Covered by the v20.0 regression suite (see v20.0).
- **v14.0 (13 Dec 2026)** — Dark mode toggle in the header (full dark-navy theme, choice saved in the browser, first visit follows the system setting). All 11 pages and demo limits unchanged. Covered by the v20.0 regression suite (see v20.0).
- **v13.0 (13 Dec 2026)** — Home Pause / Resume button synced with the dashboard control, header badge and bot status; dashboard feed severity filter (All / High / Medium / Low) with new rows respecting the active filter. All 11 pages and demo limits unchanged. Covered by the v20.0 regression suite (see v20.0).
- **v12.2 (13 Dec 2026)** — Home LIVE DEMO panel (live clock, threat level, live stats, first five feed rows, big dashboard button, all updating every second), dashboard feed seeded with 5 rows on load, and a Google Drive preview note explaining the file must be downloaded and opened in a browser because Drive preview blocks JavaScript. All 11 pages, v10.2 menu fix and demo limits unchanged. Covered by the v20.0 regression suite (see v20.0).
- **v12.1 (13 Dec 2026)** — Threat Hunting and Detection Engineering demo pages (hunts with fixed invented findings, 7 toggleable plain-word detection rules with live coverage score and sample-log test), original SVG dashboard charts (Decisions Over Time bars, Verdict Mix donut, demo data only), tighter phone layout (single-column grids below 600px, overflow-x clip, 96px bottom clearance, scroll padding for the bottom nav), and a SQL-injection pattern fix so `' OR '1'='1` is now caught in log analysis and detection tests. All 9 existing pages, v10.2 menu fix, clock and bottom-nav behaviour unchanged. Tested 115/115, 0 JS errors.
- **v11.0 (13 Dec 2026)** — Peak performance and polish: cached DOM lookups, hoisted time formatter, debounced IP search, timers pause when the tab is hidden and resume on return; consistent spacing scale, refined cards/panels, clearer headings, mobile tables scroll inside their panel. All 9 pages, v10.2 menu fix, clock and bottom-nav behaviour unchanged. Tested 82/82, 0 JS errors.
- **v10.2 (13 Dec 2026)** — Phone bug fixes from Joel's screenshot: CSS cascade bug made the mobile nav permanently open (covering half the page) and the hamburger look dead — fixed with a late, higher-specificity mobile override; nav is now an absolute dropdown, fully hidden when closed, with a visible ✕ Close button, scrim tap, Escape and link-tap closing, body scroll lock while open; compact phone header; 88px bottom clearance for the bottom nav; clock now shows the real time immediately. Tested 42/42, 0 JS errors.
- **v10.1 (13 Dec 2026)** — Professional polish: system sans-serif typography, larger hero heading, consistent spacing/radii/padding, refined softer dark palette with consistent green accent, polished buttons, tables, badges and card hover states. Then rebuilt as a multi-page site (9 page views in the single file) with a clean light professional look — white background, dark navy header, large hero area with navy title card — plus a MESH Networks technology card and every icon/button/nav item wired to a real page. No features removed, all demo limits kept. Version bumped to v10.1 at Joel's request.
- **v10.0 (13 Dec 2026)** — Defence-technology redesign: clean header with in-app nav (Products / Services / Technology / News / Showroom / Contact), original SVG network-mesh hero ("Defensive technology for a safer future"), demo domain cards (Land, Maritime, Air, Joint & multi-domain, Interoperability), expandable technology cards (AI, ML, Cloud, Cybersecurity, Mobile, AR) plus Computer Vision (demo network data only, no facial recognition, no people tracking) and NLP (demo log-text analysis) detail sections, demo News and Contact sections. Matrix code rain now a toggleable theme, OFF by default. All v2.1 live features kept. Version jumped to v10.0 at Joel's request.
- **v2.1 (13 Dec 2026)** — Real-time: 1-second live feed, live clock, LIVE/PAUSED badge, live stats every tick, live threat level from the last 10 attacks. Matrix-style layout (black/green, code-rain canvas, pausable, reduced-motion aware) with a military-style tactical look, and app + desktop layouts (phone bottom nav, desktop multi-column command centre). TEST-NET demo IPs, DEMO labelling and defensive-only limits kept.
- **v2.0 (13 Dec 2026)** — Added real local log analysis (paste or upload, chunked parsing, in-browser only), firewall-rule export (.txt), incident reports (.txt and .csv, labelled DEMO), expanded hardening checklist to 10 standard items, and peak-performance upgrades (chunked parsing, single-row feed appends, cached stat writes, DocumentFragment renders). Version bumped to v2.0.
- **v1.0 (13 Dec 2026)** — First release. Defensive-only demo bot with live simulated attack feed, auto-block toggle, safety score, blocked IPs, firewall rules, checklist, AI suggestions, incident log and demo log. Peak-performance build: single file, no external dependencies, minimal re-renders.

---
© 2026 Joel Garland / Xgo — All rights reserved. Do not copy, redistribute or use commercially without permission.

## Contribute

Want to help add to this project? See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions are welcome via pull request and are licensed to Joel Garland / Xgo — see CONTRIBUTING.md for details.
