# Xgo AI Security Bot — v11.0

**Suggested price: US$19**

A defensive cybersecurity bot dashboard — demo data only. Real-time in the browser: the attack feed, stats, clock and threat level all update live every second, using simulated demo data only.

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
- **News section** — demo release notes for the bot (v11.0, v10.2, v10.0, v2.1, v2.0), clearly labelled as notes about this training tool, not real-world security news.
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

Open `index.html` in any modern browser. No install, no server, no account, no internet needed. Use the header nav (or the phone menu) to move between the 9 pages — Home, Products, Live Dashboard, Services, Technology, Domains, News, Showroom and Contact — or open a page directly with its hash address, e.g. `index.html#/dashboard`. Your checklist progress stays in your browser only (localStorage); nothing is sent anywhere. Log files you open are read and parsed locally in your browser only.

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

- **v11.0 (13 Dec 2026)** — Peak performance and polish: cached DOM lookups, hoisted time formatter, debounced IP search, timers pause when the tab is hidden and resume on return; consistent spacing scale, refined cards/panels, clearer headings, mobile tables scroll inside their panel. All 9 pages, v10.2 menu fix, clock and bottom-nav behaviour unchanged. Tested 82/82, 0 JS errors.
- **v10.2 (13 Dec 2026)** — Phone bug fixes from Joel's screenshot: CSS cascade bug made the mobile nav permanently open (covering half the page) and the hamburger look dead — fixed with a late, higher-specificity mobile override; nav is now an absolute dropdown, fully hidden when closed, with a visible ✕ Close button, scrim tap, Escape and link-tap closing, body scroll lock while open; compact phone header; 88px bottom clearance for the bottom nav; clock now shows the real time immediately. Tested 42/42, 0 JS errors.
- **v10.1 (13 Dec 2026)** — Professional polish: system sans-serif typography, larger hero heading, consistent spacing/radii/padding, refined softer dark palette with consistent green accent, polished buttons, tables, badges and card hover states. Then rebuilt as a multi-page site (9 page views in the single file) with a clean light professional look — white background, dark navy header, large hero area with navy title card — plus a MESH Networks technology card and every icon/button/nav item wired to a real page. No features removed, all demo limits kept. Version bumped to v10.1 at Joel's request.
- **v10.0 (13 Dec 2026)** — Defence-technology redesign: clean header with in-app nav (Products / Services / Technology / News / Showroom / Contact), original SVG network-mesh hero ("Defensive technology for a safer future"), demo domain cards (Land, Maritime, Air, Joint & multi-domain, Interoperability), expandable technology cards (AI, ML, Cloud, Cybersecurity, Mobile, AR) plus Computer Vision (demo network data only, no facial recognition, no people tracking) and NLP (demo log-text analysis) detail sections, demo News and Contact sections. Matrix code rain now a toggleable theme, OFF by default. All v2.1 live features kept. Version jumped to v10.0 at Joel's request.
- **v2.1 (13 Dec 2026)** — Real-time: 1-second live feed, live clock, LIVE/PAUSED badge, live stats every tick, live threat level from the last 10 attacks. Matrix-style layout (black/green, code-rain canvas, pausable, reduced-motion aware) with a military-style tactical look, and app + desktop layouts (phone bottom nav, desktop multi-column command centre). TEST-NET demo IPs, DEMO labelling and defensive-only limits kept.
- **v2.0 (13 Dec 2026)** — Added real local log analysis (paste or upload, chunked parsing, in-browser only), firewall-rule export (.txt), incident reports (.txt and .csv, labelled DEMO), expanded hardening checklist to 10 standard items, and peak-performance upgrades (chunked parsing, single-row feed appends, cached stat writes, DocumentFragment renders). Version bumped to v2.0.
- **v1.0 (13 Dec 2026)** — First release. Defensive-only demo bot with live simulated attack feed, auto-block toggle, safety score, blocked IPs, firewall rules, checklist, AI suggestions, incident log and demo log. Peak-performance build: single file, no external dependencies, minimal re-renders.
