# Xgo AI Security Bot — v2.1

**Suggested price: US$19**

A defensive cybersecurity bot dashboard — demo data only. Real-time in the browser: the attack feed, stats, clock and threat level all update live every second, using simulated demo data only.

## What it is

Xgo AI Security Bot watches for attacks and defends your own demo site. A live simulated attack feed arrives every few seconds, the bot blocks or monitors each one, and you can see the threat score, blocked IPs, firewall rules, a security checklist, AI hardening suggestions and an incident log — all on one screen.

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
- **Peak performance** — single file, zero external resources, no fetch/XHR, minimal re-renders (feed ticks every 2 seconds and appends one row, stats update only on change), `content-visibility` on cards/panels, fast offline loading
- **2027-spec design** — clean glassy cards, rounded corners, soft shadows, good dark contrast, 44px touch targets, visible focus rings, `prefers-reduced-motion` support, responsive phone + desktop

## How to use

Open `index.html` in any modern browser. No install, no server, no account, no internet needed. Your checklist progress stays in your browser only (localStorage); nothing is sent anywhere. Log files you open are read and parsed locally in your browser only.

## Honest limits — defensive only, prototype / training tool

- **Demo data only.** Every attack, IP, score, rule and suggestion on this page is invented example data. No live network, no real attacks, no real blocking.
- **Defensive only.** This bot defends your own demo site and teaches good security practice. It does not attack, scan or probe anyone else's systems, and it performs no surveillance of people.
- **Prototype / training tool only.** This is a learning prototype, not a production security product.
- **NOT certified, NOT audited, NOT military-grade, NOT contract-ready.** It has not been independently security-audited or certified to any standard, and it is not suitable for defence, government or contract use. Any real defence use would need proper accreditation, independent audit and legal advice first.
- **Not a real security service.** Not a firewall, antivirus or intrusion-detection system. Do not rely on it to protect a live site — get a real security review first.
- **Demo AI only.** The hardening suggestions are simulated tips, not a real AI service and not advice for a live site.
- **Log analysis is local pattern-matching only.** It counts common patterns in logs you paste or open; it is not a SIEM, it cannot detect every attack, and a clean result does not mean a system is safe.

## Changelog

- **v2.1 (13 Dec 2026)** — Real-time: 1-second live feed, live clock, LIVE/PAUSED badge, live stats every tick, live threat level from the last 10 attacks. Matrix-style layout (black/green, code-rain canvas, pausable, reduced-motion aware) with a military-style tactical look, and app + desktop layouts (phone bottom nav, desktop multi-column command centre). TEST-NET demo IPs, DEMO labelling and defensive-only limits kept.
- **v2.0 (13 Dec 2026)** — Added real local log analysis (paste or upload, chunked parsing, in-browser only), firewall-rule export (.txt), incident reports (.txt and .csv, labelled DEMO), expanded hardening checklist to 10 standard items, and peak-performance upgrades (chunked parsing, single-row feed appends, cached stat writes, DocumentFragment renders). Version bumped to v2.0.
- **v1.0 (13 Dec 2026)** — First release. Defensive-only demo bot with live simulated attack feed, auto-block toggle, safety score, blocked IPs, firewall rules, checklist, AI suggestions, incident log and demo log. Peak-performance build: single file, no external dependencies, minimal re-renders.
