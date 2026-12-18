# Punch List

A work-intake and prioritization tool for a small digital publishing agency team. Designed and built by Gio Velez.

**Status:** in daily use by the team since November 2026. The source code is private; this repository describes what the tool does and how it is built.

**Tech highlights:** a Slack app that files tickets and runs FIRE alerts with an Acknowledge button; access rules enforced server-side in Grist; vanilla JavaScript with no framework and no build step; 953 unit tests and 3,244 browser checks in Chromium and WebKit; mutation tests on the Slack alert rules; a CI gate that fails code shipped without tests or a spec; a self-healing watchdog on the database engine.

![This week's sprint, one card per team (sample data)](screenshots/sprint-1280.png)

## The problem

Requests to the production team (web development, design, video) arrived through email, Slack, calls and a project tracker. Each channel had its own idea of what came first, asks made in a meeting were easy to lose, and project managers could not see where their requests stood without asking.

## Why not Jira or ClickUp?

Those tools are built for teams that already work inside them. This team's asks start in email, Slack and calls, and many never became a ticket. Punch List is built around three differences:

- **Sprints in one click.** No board setup and no fields to fill in. Each team gets this week's sprint card, and one click plans a request into this week or one of the next three. Every role sees the same sprint page.
- **Nothing gets lost.** A scheduled intake job reads email, Slack and meeting notes, and an AI step flags the asks that never became a request and drafts the brief. A person confirms before anything enters the list. A daily digest then flags late work and rows that need a decision.
- **File it where the ask happens.** A Create ticket shortcut on any Slack message opens a form already filled from that message. One click on Create files the request, with a link back to the thread. Urgent work gets chased in Slack too: a FIRE is posted to the team channel naming the person responsible, and it keeps pinging until someone acknowledges it.

## What Punch List does

- **One ranked list.** Every request lives in one list with an urgency (FIRE, High, Normal, Low), a due date, a client, a size and the person working on it now.
- **Sprints.** Each team has a weekly sprint card. A picker plans a request into this week or one of the next three.
- **Backlog in working order.** One list across all clients: High first, then the earliest due date, then the oldest request.
- **Projects.** Work that runs in phases gets a project card with a timeline, planned hours per phase and the inputs the client still owes.
- **Role views.** The owner, team leads, project managers and the production team each see what they need. Project managers see their own requests first.
- **Client view.** Each client gets a private page with their requests in working order, a plain status and a comment thread per request.
- **Intake.** A scheduled job reads email, Slack and meeting notes and turns asks into candidate requests. An AI-assisted triage step drafts the brief; a person decides what enters the list.
- **Slack app.** Three jobs, all in Slack:
  - *Create ticket.* A message shortcut opens a form filled from the message: title, requester, team, due date, who is responsible and who checks the work. Only active team members can file; guests from other companies are refused.
  - *FIRE alerts.* A new FIRE posts to the team channel with the responsible person mentioned and an Acknowledge button. Until someone acknowledges, it pings that person at 15 and 45 working minutes, adds the owner at 75, then pings both every 30 minutes. The clock runs only Monday to Friday, 8 AM to 6 PM Eastern, so nobody gets paged at night.
  - *Direct messages.* The person tagged in a comment gets a DM with a link to the ticket. So does whoever acts next when a request changes hands: assigned, ready for QA, edits needed, blocked or done.
- **In-app notifications.** A bell sorted by what needs you, and a toast when something new does.
- **Daily digest.** A weekday digest flags late work, rows that need a decision and new comments.
- **Ticket panel.** Each request opens a panel with what to do, done-when checks, links, images and comments.
- **Roadmap button.** The team sees what is coming next and what just shipped, inside the tool.

## How it is built

| Part | Technology | Role |
|---|---|---|
| Data and rules | [Grist](https://www.getgrist.com/) (self-hosted) | Tables, formula columns and access rules: who can edit which field on which row |
| Front end | Vanilla JavaScript custom widget, no framework, no build step | Every view, the ticket panel, sprint and project cards, per-person section order |
| App and sign-in | Small Node.js proxy | Google sign-in, serves the widget, health checks, the Slack app (shortcut, buttons, alerts and DMs) |
| Intake and digest | Python, run on a schedule | Reads email, Slack and meeting notes; writes the digest |

More detail: [docs/architecture.md](docs/architecture.md).

## Screenshots

All screenshots use invented clients and people. They are rendered from the real widget code running against the offline test harness, a fake Grist loaded with sample rows.

| Ticket panel, laptop | Sprint page, phone | Ticket panel, phone |
|---|---|---|
| ![Ticket panel with done-when checks at 1280 pixels](screenshots/ticket-panel-1280.png) | ![Sprint page at 390 pixels](screenshots/sprint-390.png) | ![Ticket panel at 390 pixels](screenshots/ticket-panel-390.png) |

## Engineering

Numbers below were read from the private code repository on 18 December 2026. The repository started on 6 November 2026; six weeks in it has 184 commits, 147 merged pull requests and 55 tagged releases.

### Tests

| Suite | Tool | Tests |
|---|---|---|
| Widget library (sorting, rights checks, sprint weeks, roadmap data) | node:test | 309 |
| Proxy (sign-in, sessions, client page, health checks, Slack app, alerts and DMs, all faked) | node:test | 232 |
| Intake (meeting, email and Slack readers on fixtures) | Python unittest | 318 |
| Daily digest | Python unittest | 51 |
| App watchdog and packaging | node:test | 13 |
| Schema change plans and access rule parser | Python unittest | 24 |
| CI gate scripts | Python unittest | 6 |
| **Total unit tests** | | **953** |

**Mutation tests.** The Slack DM sender and the FIRE alert rules have a second check: a script removes one rule at a time from a copy of the code (who may acknowledge, the ping schedule, the night and weekend pause, the lock that stops double messages, the dry-run guard) and confirms the unit tests then fail. All 38 mutants are caught.

| Browser suite (real widget on a fake Grist) | Checks per browser |
|---|---|
| Sprint page (cards, FIRE first, carried work, roles, phone layout) | 323 |
| Inline editing in the ticket panel | 184 |
| One sprint page for every role | 172 |
| Header, search and View panel | 171 |
| Projects card and locked sprint rows | 167 |
| Ticket panel | 140 |
| Sprint picker (plan into this week or the next three) | 110 |
| Personal section order (drag, keyboard, phone) | 80 |
| Board view (drag between status columns, Undo) | 74 |
| Raise a FIRE and pick who acts on it | 79 |
| Notification bell, needs-me tiers | 49 |
| QA person field on each request | 33 |
| Restart screen on the real proxy with Grist stopped and started | 40 |
| **Total per browser** | **1,622** |

Every suite runs in Chromium and in WebKit (the Safari engine): 3,244 browser checks, all passing on 18 December 2026.

Each browser suite opens the real widget in Playwright, inside a page whose Grist API is a small fake that applies, refuses or delays writes the way Grist does. It runs at 1280 and 390 pixels wide (some suites also at 990), with no network: any request that tries to leave the page is aborted. A second tier of 22 proof scripts runs every schema and access rule change against a local copy of the production document before it ships.

### CI gate

GitHub Actions runs the offline tier on every pull request and every push to main: all unit tests, the proxy and watchdog tests, the digest and intake tests. Two extra checks run on pull requests:

- **test-touch** fails the pull request when code changes without a test change.
- **spec-touch** fails a feature or fix branch when the code changes without its written spec.

The browser suites need Playwright and run on the developer machine before each release.

### Security

- **Rules on the server.** Grist access rules decide who may change which field on which row. The widget only shows or hides controls; a write the rules refuse is refused by Grist. For example, anyone may raise a request to FIRE, but only the owner or a lead may downgrade it.
- **Google sign-in.** The proxy verifies the Google ID token against Google's published keys and checks the company domain on the server, not only through the login hint. Sessions are HMAC-signed cookies compared in constant time.
- **Client pages.** Each client gets a private link with a random key. The proxy builds every answer from a named list of safe fields kept in one file; nothing Grist returns is passed through. Unknown, reset and internal keys all get the same 404, and client traffic runs in its own request pool so it cannot slow the team.
- **Slack requests.** Every request from Slack is checked against the app's signing secret (HMAC SHA-256, compared in constant time) and refused when it is more than five minutes old. Slack gets its answer within three seconds even when a handler is slow. Log lines name channel and user ids, never message text.
- **No double messages.** The app runs on more than one worker. Each DM, FIRE post and ping is claimed with an atomic file lock first, so two workers never send the same message twice.
- **Off until switched on.** The Slack features ship in dry run: they log what they would send and write nothing until an environment switch turns them on.
- **Secrets.** API keys and the OAuth client secret live in the macOS Keychain locally and in the host's environment settings in production, never in the repository.
- **Schema changes.** Every change script is a dry run by default, runs a preflight, takes a backup of the document and writes an undo file before it writes, then verifies the result.

### Performance and reliability

- **Small and plain.** No framework, no build step. The whole widget (HTML, CSS, JavaScript) is about 620 KB unminified and about 175 KB gzipped.
- **Page speed.** Lighthouse performance score, median of three lab runs of the widget with sample data: 97 on desktop and 71 on the mobile preset. The lab server sent files uncompressed, so the mobile number is a floor: production compresses at the host.
- **Watchdog.** Every minute a deep health check reads one record through the formula engine. After two failed checks in a row the app restarts the Grist process, at most once every 10 minutes and three times an hour. It was added after an incident where the engine died silently for about a day.
- **Health checks.** A plain health endpoint for the host, a deep one that proves the data can be read, and a ready endpoint.
- **Restart screen.** While Grist restarts, users see a short restart card instead of a gateway error, and the page reloads by itself when Grist is back.

## How changes ship

- **Spec first.** Every change starts as a short written spec with its scenarios, then tests, then code.
- **One pull request per change**, reviewed by a second, independent review pass before merge.
- **Safe releases:** every widget release is tagged so it can be rolled back in one step.
- **Design before code:** larger changes start as a clickable mockup that the users approve.

## My role

Product owner, designer and builder. I gathered the requirements from the team, wrote the specs, designed the screens, built the tool with AI coding assistants, ran the QA and rolled out each release.

## Roadmap

See [ROADMAP.md](ROADMAP.md).

## Contact

Gio Velez, on GitHub [@GVelez01](https://github.com/GVelez01).
