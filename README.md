
# Outlook Account Generator (Unofficial)

> **⚠️ Disclaimer:** This tool is provided for **educational and research
> purposes only**. Automating account creation or bypassing CAPTCHAs may
> violate the Terms of Service of Microsoft/Outlook and could result in
> account suspension, legal action, or other penalties. Use at your own
> risk and only in environments where you have explicit permission.

## Overview

A simple Node.js script that attempts to automate the creation of Outlook
(Hotmail) accounts. It leverages a headless browser and a CAPTCHA-solving
service to complete the registration flow, and can be driven via proxies.

**Note:** As of the last update, the FunCaptcha solver provided by 2Captcha
no longer works reliably with Outlook's registration page. You will need to
integrate an alternative solving service or manually solve the challenge.


## Features

- Generates Outlook accounts using the web registration page
- Supports proxy rotation (residential/ISP proxies with authentication)
- Sends results to a Discord webhook (optional)
- Basic template; intended to be extended with your own solving logic


## Prerequisites

- [Node.js](https://nodejs.org/) 14+ installed on your system
- A valid 2Captcha API key (or equivalent) if you plan to solve CAPTCHAs
- Proxies in the form `host:port:user:pass` saved one per line in
  `proxies.txt`
- (Optional) a Discord webhook URL for notifications
- `chromedriver` or the appropriate WebDriver for your browser on PATH


## Installation

```bash
# clone repository
cd outlook-generator
npm install
```

Copy `.env.example` (if you create one) or set environment variables
manually:

```ini
# .env
TWOCAPTCHA_KEY=your-2captcha-key
DISCORD_WEBHOOK=https://discord.com/api/webhooks/...
```

Add `proxies.txt` containing your proxy list.


## Usage

Run the generator with:

```bash
npm start
```

The script will read `main.js`, insert the API key and webhook from
environment variables or directly modify the file as originally written.
Proxies are loaded from `proxies.txt` and used one-by-one for each
registration attempt.

### Developing your own solver

Since the built-in FunCaptcha handling is broken, you should:

1. Replace or wrap the 2Captcha calls in `main.js` with another service’s
   API.
2. Alternatively, pause execution and solve the captcha manually in the
   browser window.
3. Ensure you handle timeouts, rate limits and error responses gracefully.


## Configuration

- **2CAPTCHA key:** set in `main.js` or via environment variable
- **Discord webhook:** optional; used to send account details as they are
  generated
- **proxies.txt:** one proxy per line, format `ip:port:user:pass`


## Limitations & Maintenance

- Outlook aggressively updates its signup flow; this code may break at any
  time and will require frequent maintenance of selectors and request
  patterns.
- The project is intentionally minimal; it does **not** implement retries or
  sophisticated error handling.
- You are responsible for rotating any exposed API keys or tokens.


## Ethical & Legal Notice

Do **not** use this project to spam, evade bans, or otherwise abuse
Microsoft services. Conduct any experiments in controlled environments and
respect the rights of the service provider and other users.

---

*Generated/rewritten by an automated assistant based on the original
README.*
