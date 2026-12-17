# KrazyRadar — Local Buyer Highlighter (Public Proof Showcase)

> **Public Showcase Only:** This repository contains verified proof screenshots and architecture documentation only. The full Chrome extension source code is maintained in a **private proprietary repository** with zero source files published here.

---

## What KrazyRadar Does

KrazyRadar is a **100% local, read-only Manifest V3 Chrome extension** built to speed up manual buyer discovery on Reddit without scraping, background crawling, or external network requests.

- **Zero External Network Requests:** No `fetch()`, `XMLHttpRequest`, `sendBeacon`, `WebSocket`, or Reddit API requests. It inspects only the visible DOM of Reddit tabs you manually open.
- **Zero Background Crawling or Timers:** No service worker, no `setInterval` polling, no automated clicking, scrolling, or messaging. A cleanly debounced `MutationObserver` updates highlights only when new posts render in the active tab (such as infinite scroll).
- **Minimal Manifest V3 Permissions:** Strictly `activeTab` and `storage` (no `cookies`, no `webRequest`, no `host_permissions`, no `<all_urls>`). Content scripts run strictly on `https://www.reddit.com/*` and `https://old.reddit.com/*`.
- **Local DOM Buyer Filtering:** Highlights genuine hiring/build-intent posts with crisp emerald borders and category badges (`[TRADING BUYER]` or `[AUTOMATION BUYER]`) while dimming `[For Hire]`, `[Offering]`, and self-promotion noise.
- **1-Click Async-Only Pitch Copy:** Injects a compact inline bar on matched posts with auto-selected category pitch copy, a clean plain-text copy option, and inline `Copied!` confirmation. Line 1 is automatically customized from the post topic and sanitized to enforce a 100% async written-spec workflow.

---

## Verified Proof Screenshots

### 1. Local Reddit DOM Highlighting & Inline Async Pitch Bar

Captured via Playwright against the local offline verification fixture (zero external requests, zero account data). `[Hiring]` trading and automation posts receive emerald highlights and inline copy controls (including `Copied!` feedback), while `[For Hire]` self-promotion is cleanly dimmed with zero injected buttons:

![KrazyRadar Reddit Highlight Proof](docs/krazyradar_reddit_highlight.png)

### 2. Extension Popup Controls & Quick-Launch Searches

Compact popup displaying live active-tab buyer counts (`Trading`, `Automation`, `Dimmed`), an `Enable / Pause` toggle persisted in `chrome.storage.local`, one-click Reddit buyer search shortcuts (`r/forhire Hiring`, `r/TradingView`, `r/algotrading`, `r/Forex`, `r/n8n`, `r/automation`), and rolling 24-hour X/Twitter hiring search links:

![KrazyRadar Extension Popup Proof](docs/krazyradar_popup.png)

---

## Offline Verification Results

| Check | Result |
| :--- | :--- |
| **JavaScript Syntax (`node --check`)** | **PASS** (`content.js`, `popup.js`, `tests/verify.mjs`) |
| **Manifest V3 Schema & Static Hygiene Audit** | **PASS** (`activeTab` + `storage` only, strict Reddit-only match patterns, zero network primitives, zero background timers) |
| **Modern Reddit (`www.reddit.com`) Fixture** | **PASS** (`[Hiring]` trading & n8n highlighted + async pitch copied with sanitized Line 1; `[For Hire]` / `[Offering]` dimmed with 0 bars; neutral post untouched; dynamic infinite-scroll post detected) |
| **Classic Reddit (`old.reddit.com`) Fixture** | **PASS** (`[Hiring]` highlighted, `[For Hire]` dimmed with 0 bars) |
| **Popup UI & Controls Fixture** | **PASS** (live counts, Enable/Pause toggle state sync, all 8 quick-open search targets verified) |
| **Runtime & Network Hygiene** | **PASS** (`0` console errors, `0` page errors, `0` external network requests) |

---

## Included Files (Zero-IP Showcase)

- [`docs/krazyradar_reddit_highlight.png`](docs/krazyradar_reddit_highlight.png) — Offline Playwright verification screenshot of the local DOM highlighter and inline copy bar.
- [`docs/krazyradar_popup.png`](docs/krazyradar_popup.png) — Offline Playwright verification screenshot of the extension popup UI.
- [`COPYRIGHT.txt`](COPYRIGHT.txt) — Proprietary ownership notice.
- [`README.md`](README.md) — Public documentation and verification summary.

---

## Direct Async Contact (100% Written Spec)

For custom local browser extensions, TradingView / MT5 / Binance execution safeguards, or n8n / Apify automation builds:

- **Author:** Rajab Ali (`@KrazyArcher`)
- **Email:** [rajebali45@gmail.com](mailto:rajebali45@gmail.com)
- **Live PropGuard Showcase:** [https://propguard-engine.pages.dev](https://propguard-engine.pages.dev)
