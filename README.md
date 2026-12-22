# Portfolio

Case studies of software I designed, shipped and run. The product code is private, so these pages cover the problem, the architecture and the parts that were hard. Screenshots use sample data.

**Contents:** [Qahwetna](#qahwetna) · [Game Zone](#game-zone) · [Dan](#dan) · [Main Brain](#main-brain) · [Calling cockpit](#calling-cockpit) · [Lead risk scoring](#lead-risk-scoring) · [Follow-up engine](#follow-up-engine) · [Masrofati](#masrofati) · [Budgiverse](#budgiverse)

---

## Qahwetna

**Point of sale for cafes, on Windows and in the cloud**

![Qahwetna floor view with tables, takeaway and delivery orders](images/qahwetna.png)

![Order screen: menu, bill and payment](images/qahwetna-order.png)

![Sales reports](images/qahwetna-reports.png)

*Labels are translated to English for these pictures. The app itself is in Arabic, for cafes in Egypt. Sample data.*

**Problem.** Some cafes have a Windows PC. Others only have a phone or a tablet. Both need the same orders, shifts and reports.

**Architecture.** The server that runs on a cafe's PC also runs as a hosted service. Each cafe gets its own Linux user, its own systemd process and its own encrypted SQLite database on Ubuntu 24.04 (Oracle Cloud, ARM), behind Caddy with automatic HTTPS. Cloudflare Workers handle licensing and sync.

**Hard parts**
- The internet-facing side follows stricter rules than the in-cafe one: 19 routes are blocked and default PINs are refused.
- Upgrades hold traffic and never restore over an order that was already accepted.
- Backups go to object storage with a restore check, and every deploy ends with a health check.

**Testing.** About 1,800 automated tests.

**Stack.** .NET 10, SQLite, Ubuntu, systemd, Caddy, Oracle Cloud, Cloudflare Workers

---

## Game Zone

**Offline-first management for PlayStation and billiards venues**

![Game Zone sessions and devices with live timers](images/game-zone.png)

*Sample data.*

**Problem.** A venue bills by the minute and cannot stop when the internet does.

**Architecture.** A desktop window shows a Next.js interface that talks to a FastAPI server and SQLite on the same PC. An optional Cloudflare Worker relays online bookings, room orders and an owner page for the phone.

**Hard parts**
- Session times are stored in UTC, so a clock change cannot add or remove a paid hour.
- The venue PC holds the connection open, so bookings reach a machine the relay cannot call.
- Start-up is faster on weak PCs because database checks run in the background.

**Testing.** 890 automated tests.

**Stack.** Python, FastAPI, Next.js, TypeScript, SQLite, Cloudflare Workers, Durable Objects

---

## Dan

**Voice and chat assistant with automatic fallback**

![Dan control room overview](images/dan.png)

![Scheduled routines](images/dan-routines.png)

*The control room. All values are sample data.*

**Problem.** A phone call has no error screen. If one provider fails mid-sentence, the call still has to continue.

**Architecture.** A Cloudflare Worker with two Durable Objects runs chats and calls. Speech goes through streaming speech-to-text with a second provider on standby, then a language model, then neural text-to-speech. The assistant routes across 20+ language models from three providers with automatic fallback. Telegram and an Android app are the front ends.

**Hard parts**
- Long replies run inside a Durable Object, so the platform time limit does not cut them off.
- A call that loses its model says so out loud.
- Models can be compared and switched from Telegram, under a monthly spend cap.

**Testing.** About 430 automated tests.

**Stack.** JavaScript, Cloudflare Workers, Durable Objects, D1, OpenRouter, Flutter

---

## Main Brain

**The linked knowledge base Dan works from**

![Obsidian graph view with note names hidden](images/main-brain.jpg)

*The graph view in Obsidian, with names hidden.*

**Problem.** Several projects run at once, and an assistant is only useful if it knows where each one stands.

**Architecture.** An Obsidian vault keeps the status, decisions and history of every project, with related notes linked together. Dan reads it to answer questions and plan the day. A sync script mirrors it to a private GitHub repository.

**Hard parts**
- Changes flow both ways between the laptop and the cloud, so a conflict stops the sync instead of overwriting work.
- Every file is scanned for keys and tokens before it leaves the laptop.

**Stack.** Obsidian, PowerShell, Git, GitHub

---

## Calling cockpit

**Automates a web phone that has no API**

![Calling cockpit during a sample call](images/calling-cockpit.png)

*Sample contact and script.*

**Problem.** The phone system only existed as a web page, so every call, note and outcome was manual.

**Architecture.** A desktop app walks a call list, drives the web dialer through a real browser and writes outcomes to CSV, SQLite and Google Sheets.

**Hard parts**
- It detects call states from the page and recovers from stalls under strict deadlines.
- Lists are cleaned and deduplicated before dialling.
- It resumes in the middle of a list without calling anyone twice.

**Testing.** 280+ automated tests.

**Stack.** Python, PySide6, Playwright, SQLite, Google Sheets API

---

## Lead risk scoring

**Ranks about 1,400 companies and explains every score**

**Problem.** Paid data credits were too expensive to spend on companies that were never a fit.

**Architecture.** Companies are filtered for fit first and enriched second. A weighted model then ranks each one on fit, risk, freshness and evidence.

**Hard parts**
- Every score comes with a written reason, so a person can check it.
- Filtering happens before enrichment, so credits only go to likely fits.

**Stack.** Python, web data collection, REST APIs

---

## Follow-up engine

**Drafts email follow-ups that a person must approve**

![Follow-up engine draft review](images/follow-up-engine.png)

![Lead inbox](images/follow-up-leads.png)

*Sample companies and drafts.*

**Problem.** Automated follow-ups are risky when a draft can invent a claim or attach the wrong report.

**Architecture.** A desktop workspace binds each report to its domain, drafts from the supplied evidence and queues the result for review.

**Hard parts**
- Generated PDFs are parsed back and identity-checked before use.
- Sending needs an approved, unchanged draft. Generated text can never send an email by itself.
- A reply stops the sequence, and daily limits and an audit trail are built in.

**Stack.** Node.js, Electron, Python, Gmail

---

## Masrofati

**Turns bank SMS into balances and budgets**

![Home, transactions and monthly report](images/masrofati.png)

![Budget, insights, trend and data controls](images/masrofati-insights.png)

![Dark mode](images/masrofati-dark.png)

*The real app reading invented messages. Sample data.*

**Problem.** Many bank and wallet transactions arrive only as text messages.

**Architecture.** A native Android app reads the messages on the phone and builds balances, categories, budgets and reports.

**Hard parts**
- One general reader handles Egyptian banks without a template for each.
- Amounts are stored as whole minor units, never decimals.
- The balance printed in each message is a checkpoint, and the app shows any gap against its own total.

**Stack.** Java, Android

---

## Budgiverse

**Shopify storefront for a graphic T-shirt brand**

![Budgiverse product page for the Goodbye T-shirt](images/budgiverse.png)

*Product page.*

**Architecture.** A customised Online Store 2.0 theme on Shopify's Dawn base, with custom product pages, photo zoom and a story for each shirt.

**Hard parts**
- Raw output is escaped across the theme to close unsafe HTML writes.
- Layout shift was removed by fixing how fonts and the hero image load.
- Every change passes theme checks, tests, a secret scan and a preview theme before going live.

**Scale.** More than 640 commits over eight months.

**Stack.** Liquid, CSS, JavaScript, Shopify

---

[LinkedIn](https://www.linkedin.com/in/best007) · [GitHub](https://github.com/zero-day-007)
