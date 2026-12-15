<div align="center">

<img src="icons/icon128.png" alt="TechFinder logo" width="96" />

# TechFinder — Website Technology Profiler

**Find out what any website is built with — CMS, frameworks, servers, CDNs, analytics, payments and more.**

Free forever · 100% local detection · No accounts · No telemetry

![Manifest V3](https://img.shields.io/badge/Manifest-V3-4285F4?logo=googlechrome&logoColor=white)
![Chrome 116+](https://img.shields.io/badge/Chrome-116%2B-34A853?logo=googlechrome&logoColor=white)
![Version](https://img.shields.io/badge/version-1.3.0-234be0)
![Telemetry](https://img.shields.io/badge/telemetry-none-22c55e)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-8b5cf6)

[Features](#-features) · [Installation](#-installation) · [Usage](#-usage) · [Dashboard](#-dashboard) · [Privacy](#-privacy) · [Permissions](#-permissions) · [Settings](#%EF%B8%8F-settings)

</div>

---

## 🔎 Overview

TechFinder is a **Manifest V3 browser extension** that profiles the technology stack of any website. Click the toolbar icon (or press <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>T</kbd>) and TechFinder fingerprints the page — entirely on your device — then shows detected technologies with confidence levels, a security-header audit with an **A+ to F grade**, page metadata, and server/CDN details.

It goes well beyond detection: bulk-scan lists of URLs, watch sites for stack changes over time, diff rescans, and look up where a site lives (IP, DNS records, hosting ASN, and domain registration via RDAP).

> **Original fingerprint engine.** Detection rules are built in-house — no third-party detection APIs, no accounts, and results stay on this device.

<!-- Add screenshots when ready:
<div align="center">
  <img src="docs/screenshot-popup.png" width="320" alt="Popup scan" />
  <img src="docs/screenshot-dashboard.png" width="520" alt="Dashboard" />
</div>
-->

## ✨ Features

### 🧬 Technology detection
- Detects **CMS, frameworks, JS libraries, servers, CDNs, analytics, payments, chat widgets, consent tools** and more
- Multiple signal sources: HTTP headers, cookies, meta tags, DOM markers, `window` globals (via a lightweight MAIN-world hook), script bodies, and CSS custom properties
- **Confidence levels** per detection, optional **version detection**, and optional weak-signal matching
- **Custom fingerprints** — extend the built-in database with your own rules
- Toolbar **badge** shows the number of technologies found on the current site

### 🛡️ Security audit
- Grades every scan **A+ → F** based on HTTPS, HSTS, CSP, `X-Frame-Options`, `nosniff`, Referrer-Policy, Permissions-Policy, COOP/CORP
- Flags mixed content, server/version disclosure, `X-Powered-By` leakage, and third-party asset domains
- Checks cookie `Secure` / `HttpOnly` flags, with actionable findings per check

### 🌐 Website Net (network intelligence)
- **DNS over HTTPS**: A, AAAA, CNAME, NS, MX, TXT, CAA, SOA (Google DNS, Cloudflare fallback)
- **Hosting network & ASN** via Team Cymru DNS lookup, with RIPEstat fallback
- **Domain registration (RDAP)**: registrar, registrant (when publicly published), created/updated/expires dates, statuses, nameservers, DNSSEC
- **IP ownership** from regional registries (ARIN, RIPE, APNIC, LACNIC, AFRINIC)
- Shows the IP your browser *actually* connected to (CDN anycast awareness), with a 10-minute cache

### 📋 Bulk scanner
- Paste a list of URLs and scan them in a queue with configurable concurrency (1–4)
- **Pause / resume / cancel** mid-run, with per-URL status and tech counts

### 👁️ Watchlist & stack changes
- Watch sites and **rescan on demand** or automatically at browser start (politely spaced, one at a time)
- Every rescan is **diffed against the previous scan**: added ➕, removed ➖, and version-changed technologies
- "Significant changes" filter separates real stack shifts from low-confidence noise

### 🗂️ History, reports & export
- Local scan history with full reports (technologies, security, metadata, server, headers observed)
- **Export** results as JSON / CSV / report files — your data, portable
- Technology lookup, site comparison, and a browsable fingerprint database

### 🎨 Quality of life
- Full **dashboard** with dark / light / system themes
- Keyboard shortcut: <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>T</kbd>
- Two scan modes: **active tab** (live DOM + raw source) or **background fetch** (any URL)

## 📦 Installation

TechFinder is distributed as a ready-to-load unpacked extension. Requires **Chrome 116+** (or any Chromium browser: Edge, Brave, Opera, Vivaldi).

### Option A — Clone
```bash
git clone https://github.com/Adnan7156/TechFinder.git
```

### Option B — Download ZIP
Download the [latest ZIP](https://github.com/Adnan7156/TechFinder/archive/refs/heads/main.zip) and extract it.

### Then load it in your browser
1. Open `chrome://extensions`
2. Enable **Developer mode** (top-right toggle)
3. Click **Load unpacked**
4. Select the `TechFinder` folder (the one containing `manifest.json`)
5. Pin the TechFinder icon to your toolbar — done! 🎉

> On first install, the dashboard opens automatically with a quick overview.

## 🚀 Usage

| Action | How |
|---|---|
| Scan the current page | Click the toolbar icon or press <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>T</kbd> |
| Deep scan | Toggle **Deep scan** in the popup (also fetches CSS variables & script bodies) |
| Scan any URL | Use the URL scan input — no need to open the site |
| Scan many URLs | Dashboard → **Bulk Scanner** |
| Track a site over time | Add it to the **Watchlist**, then "Check now" or enable auto-check |
| See what changed | Dashboard → **Stack Changes** |
| IP / DNS / owner lookup | Dashboard → **Website Net** |
| Export your data | Export buttons in the dashboard (JSON / CSV / report) |

### Scan modes

| Mode | What it sees | Best for |
|---|---|---|
| **Active tab** | Live DOM, rendered globals, cookies, real response headers + raw source | SPAs and sites that render client-side |
| **URL fetch** | Server-rendered HTML, headers, linked scripts & stylesheets | Scanning sites without opening them; bulk runs |

> Diffs between the two modes are marked, because they observe different signals.

## 🗂️ Dashboard

| Page | Purpose |
|---|---|
| **Overview** | Recent activity and quick actions |
| **Bulk Scanner** | Queue scans with pause/resume/cancel |
| **Scan History** | All saved scan reports |
| **Watchlist** | Monitored sites and one-click rescans |
| **Stack Changes** | Added/removed/version diffs across rescans |
| **Website Net** | IP, DNS records, ASN, RDAP ownership |
| **Technology Lookup** | Search the fingerprint database |
| **Compare** | Compare sites using a given technology |
| **Fingerprint DB** | Browse built-in + custom fingerprints |
| **Settings** | Themes, scan behavior, privacy-friendly defaults |

## 🧰 What it detects (examples)

| Category | Examples |
|---|---|
| Frameworks & libraries | React, Next.js, Vue, Nuxt, Angular, Svelte, Astro, Qwik, Solid, Alpine, htmx, jQuery, Gatsby, Ember, Backbone |
| UI & styling | Tailwind-style CSS variables, MUI, Ant Design, Chakra, Radix, Bootstrap-era markers, Swiper, GSAP |
| CMS & commerce | WordPress, WooCommerce, Shopify, Squarespace, Webflow, Magento |
| Servers & CDNs | Cloudflare, Fastly, CloudFront, Akamai, Vercel, Netlify, Sucuri, Imperva |
| Analytics | GA/GTM, Matomo, Plausible, Fathom, Mixpanel, Amplitude, PostHog, Clarity, Hotjar |
| Payments | Stripe, PayPal, Razorpay, Paddle, bKash, SSLCommerz, Paytm, Adyen, Braintree |
| Widgets & tools | Intercom, Crisp, Drift, Sentry, OneTrust, Cookiebot, reCAPTCHA, hCaptcha, Turnstile, Algolia |

## 🛡️ Security grading

| Grade | Score | Meaning |
|---|---|---|
| A+ | 90–100 | Excellent header hygiene |
| A | 80–89 | Strong |
| B | 65–79 | Good, minor gaps |
| C | 45–64 | Fair — several headers missing |
| D | 25–44 | Weak |
| F | 0–24 | Poor / no protections observed |

The score rewards HTTPS, HSTS (long `max-age`), CSP, framing/MIME protections, referrer & permissions policies, and penalizes mixed content and stack/version disclosure.

## 🔒 Privacy

- **Detection is 100% local.** Fingerprinting runs in your browser; no page content is ever sent to a TechFinder server (there isn't one).
- **No accounts, no analytics, no telemetry.** Scan history and settings live in `chrome.storage` on your device.
- **Network lookups are optional and direct.** Website Net queries only public services — `dns.google` / `cloudflare-dns.com` (DoH), `rdap.org` + authoritative registry RDAP, Team Cymru DNS, RIPEstat — straight from your browser.
- **Privacy-respecting WHOIS.** Redacted registrant data is shown as "redacted", never guessed.
- **Private/local addresses are skipped** in URL scans by design (`localhost`, `127.*`, `10.*`, `192.168.*`, etc.).

## 🔑 Permissions

| Permission | Why it's needed |
|---|---|
| `storage` | Save settings, scan history, watchlist — locally |
| `tabs` | Know the active tab's URL/status to scan it and update the badge |
| `webRequest` | Read response headers/status/IP of the page you're visiting (read-only) |
| `scripting` | Collect DOM markers and `window` globals from the page being scanned |
| `activeTab` | Scan the page you explicitly invoke the extension on |
| `downloads` | Export reports (JSON/CSV) to your computer |
| Host permissions (`http/https`) | Fetch pages for URL scans, deep scans, and watchlist checks |

## ⚙️ Settings

| Setting | Default | Description |
|---|---|---|
| Theme | System | Dark / light / system |
| Auto-scan badge | On | Lightweight scan to show tech count on the toolbar badge |
| Deep scan | On | Also analyze CSS custom properties & linked stylesheets |
| Analyze scripts | On | Fetch and inspect JS bodies for stronger fingerprints |
| Detect versions | — | Attempt version extraction (may use weaker signals) |
| Weak signals | — | Include low-confidence indicators |
| Request timeout | 15 s | Per-request limit (3–60 s) |
| Bulk concurrency | 2 | Parallel scans in bulk mode (1–4) |
| Watchlist auto-check | Off | Recheck watched sites when the browser starts |
| Custom fingerprints | — | Add your own detection rules |

## 📁 Project structure

```
TechFinder/
├── manifest.json          # MV3 manifest (Chrome 116+)
├── background.js          # Service worker: scan engine, bulk jobs, watchlist, net lookups
├── content.js             # MAIN-world hook that records framework globals at document_start
├── src/
│   ├── popup/index.html   # Toolbar popup (scan current site)
│   └── dashboard/index.html  # Full dashboard (history, bulk, watchlist, net, settings…)
├── assets/                # Built UI bundles (React + Tailwind, Vite output)
└── icons/                 # Extension icons (16/32/48/128)
```

**Tech stack:** Manifest V3 service worker (ES module) · React + Tailwind CSS dashboard with hash routing · lucide-react icons · Vite-built bundles. This repository ships the ready-to-load production build.

## ⚠️ Limitations

- Browser-internal pages (`chrome://`, the Chrome Web Store, other extensions) cannot be scanned — Chrome forbids it.
- Detection is heuristic: heavily obfuscated or server-hidden stacks may be missed; some matches are inherently low-confidence.
- URL-fetch mode sees server-rendered HTML only — client-rendered frameworks may require an active-tab scan.
- RDAP/WHOIS availability varies by TLD; some registries publish no data or redact registrants.
- Non-HTML responses and private/local addresses are skipped by design.

## 🗺️ Roadmap

- [ ] Chrome Web Store release
- [ ] Screenshots & demo GIF in this README
- [ ] Firefox (MV3) compatibility
- [ ] More fingerprint categories and community-contributed rules

## 🤝 Contributing

Issues and PRs are welcome! Ideas: new fingerprints, detection accuracy improvements, UI polish, docs.

1. Fork the repo
2. Create a branch: `git checkout -b feat/my-improvement`
3. Commit your changes and open a pull request

## 📄 License

No license file has been added yet — until one is, all rights are reserved by the author. (Suggestion: add an [MIT LICENSE](https://choosealicense.com/licenses/mit/) if you want others to freely use and contribute.)

## 👤 Author

**Adnan** — [@Adnan7156](https://github.com/Adnan7156)

---

<div align="center">

If TechFinder helped you, consider leaving a ⭐ on the repo!

*Built for curiosity. Scan responsibly.*

</div>
