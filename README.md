# 🛡️ SecureLab

**An interactive playground for understanding the OWASP Top 10 — by breaking things, then fixing them.**

SecureLab is a hands-on security training platform built around a simple idea: the fastest way to understand a vulnerability is to exploit it yourself, then flip a switch and watch the exact same attack fail against a hardened implementation. Seven classic attack classes, side-by-side vulnerable and secure modes, and an AI-powered scanner that turns raw code, URLs, or HTTP requests into an OWASP-aligned security report.

**Live demo:** [securelab.vercel.app](https://securelab.vercel.app)

---

## What's inside

- **Seven attack modules**, each with a toggle between *Vulnerable* and *Secure* implementations: SQL Injection, XSS, Broken Authentication, Broken Access Control, CSRF, Command Injection, and IDOR
- **AI Vulnerability Scanner** — paste a URL, a snippet of source code (26 languages supported), or a raw HTTP request, and get back a structured report with evidence, impact analysis, and fixes you can copy straight into your codebase. Powered by the Groq API, with automatic fallback across models if the primary one is overloaded
- **Downloadable HTML reports** for URL scans, ready to share with a team or attach to a ticket
- **A live CSRF simulation** — a configurable victim account, real-time balance updates, session cookie handling, and single-use tokens, so the attack feels real instead of theoretical
- **Progress tracking** across exploits found, module completion, and overall status
- **Responsive design** that works cleanly on desktop, tablet, and mobile
- **Built-in OWASP Top 10 (2021) reference** for quick lookups while you work

## Why it exists

Most people learn the OWASP Top 10 from slide decks and CVE writeups. SecureLab takes a different approach, drawing on the same philosophy as tools like OWASP Juice Shop, DVWA, and WebGoat: let people run the actual attack against an actual (simulated) vulnerable system, see it succeed, and then see precisely what code change closes the hole.

> **Educational use only.** SecureLab is a passive, client-side simulator — it never sends attacks to real target systems. The techniques it demonstrates are for learning. Do not use them against systems you don't own or don't have explicit permission to test.

## Tech stack

| Layer | Technology |
|---|---|
| Framework | React 18 |
| Build tool | Vite |
| Language | JavaScript (ES2020+) with JSX |
| Styling | Modern CSS (Tailwind is configured but not currently driving the visual design) |
| AI Scanner | Groq API (GPT-OSS 120B, with automatic model fallback) |
| State management | React Context — no external state library |

## Getting started

**Requirements:** Node.js 18 or later

```bash
# 1. Clone the repository
git clone https://github.com/haanimudassir/CYS-Projects.git
cd CYS-Projects/SecureLab

# 2. Install dependencies
npm install

# 3. Start the dev server
npm run dev
```

Open the URL Vite prints in your terminal — typically **http://localhost:5173**.

No `.env` file or API key setup is needed to get the app running. See [Environment variables](#environment-variables) for why.

### Building for production

```bash
npm run build      # outputs to dist/
npm run preview    # serve the production build locally to sanity-check it
```

### Environment variables

None required. The Groq API key is entered directly by the user in the AI Scanner panel and stored only in `sessionStorage` for that browser tab — it's never read from an environment variable or baked into the build. Anyone using the deployed site brings their own free key from [console.groq.com](https://console.groq.com).

## How to use it

1. Open the app at `http://localhost:5173`.
2. Pick an attack module from the sidebar — SQL Injection, XSS, Broken Auth, Access Control, CSRF, Command Injection, or IDOR.
3. Run the attack in **Vulnerable** mode and watch it succeed.
4. Flip the toggle to **Secure** mode and run the same attack again — this time it gets blocked.
5. Head to **AI Vuln Scanner**, drop in a URL, source code, or an HTTP request, enter a free Groq API key, and run a scan.

## OWASP coverage

| Module | OWASP Category (2021) |
|---|---|
| SQL Injection | A03: Injection |
| XSS | A03: Injection |
| Broken Authentication | A07: Identification & Authentication Failures |
| Broken Access Control | A01: Broken Access Control |
| CSRF | A01: Broken Access Control |
| Command Injection | A03: Injection |
| IDOR | A01: Broken Access Control |

## Troubleshooting & tips

- **Groq API errors** — Confirm your key is active at [console.groq.com](https://console.groq.com) and that you haven't hit a rate limit. If the primary 120B model is congested, the app automatically retries against alternative models.
- **Port conflicts** — If 5173 is taken, Vite spins up the next available port (5174, etc.) automatically. Check your terminal output for the exact address.
- **Session resets** — Your API key and progress live in `sessionStorage` by design, so closing the browser tab wipes your key and resets module completion stats. This is a feature, not a bug — it means nothing sensitive lingers after you're done.
