# Architecture

```mermaid
flowchart LR
  subgraph People
    O[Owner and leads]
    PM[Project managers]
    T[Production team]
    C[Clients]
  end

  subgraph App["Web app"]
    PX[Node proxy: Google sign-in, health checks, Slack app]
    W[Custom widget, vanilla JS]
    CV[Client page]
  end

  G[(Grist: tables, formulas, access rules)]

  S[Slack: Create ticket shortcut, FIRE alerts, DMs]

  subgraph Jobs["Scheduled jobs (Python)"]
    IN[Intake: email, Slack, meeting notes]
    DG[Daily digest]
  end

  O --> PX
  PM --> PX
  T --> PX
  C --> CV
  PX --> W
  W <--> G
  CV <--> PX
  PX <--> G
  IN --> G
  G --> DG
  S <--> PX
```

## Data

Grist holds the data and enforces who may change what. The main tables:

- **Requests:** one row per request, with client, team, urgency, status, due date, size, the person working on it, sprint week and links.
- **People:** each person's role (owner, lead, project manager, team) and team.
- **Clients:** name, colour and the key for the client's private page.
- **Comments:** comment threads per request, including the client thread.
- **Projects and project inputs:** phases, planned hours and what the client still owes.
- **Sprints:** planned weeks per team.

Access rules live in Grist, not in the front end. For example, anyone may raise a request to FIRE, but only the owner or a lead may downgrade it.

## Front end

One static HTML, CSS and JavaScript bundle loaded as a Grist custom widget. No framework and no build step: the logic that can be tested on its own (sorting, rights checks, roadmap data) lives in a plain library file with unit tests; the views are rendered from the Grist records the widget receives.

## Intake

A weekday job reads new email, Slack mentions and meeting notes. Candidate asks go to a review store first; a request enters the shared list only when a person confirms it. A Slack emoji reaction is a shortcut that files a request directly.

## Slack app

The proxy also serves a Slack app on one signed endpoint.

- **Create ticket.** A message shortcut opens a form filled from the message. The proxy opens a loading form first, inside Slack's three-second window, then reads Grist and fills it in. Create writes one request with a link back to the message, using the same filing rules as the intake job (a shared fixture file keeps the Node and Python rules in step).
- **FIRE alerts.** A timer on one leader worker posts each new FIRE to the team channel with the responsible person mentioned and an Acknowledge button. Only that person or the owner can acknowledge. Unacknowledged FIREs re-ping on a working-hours clock (Monday to Friday, 8 AM to 6 PM Eastern) and escalate to the owner.
- **Direct messages.** Mentions in comments, and each hand-off (assigned, ready for QA, edits needed, blocked, done), send one DM to the person who acts next. Quiet hours, an opt-out list and a flood guard apply.
- **Safety.** Every request is checked against the signing secret and a five-minute clock. Every message is claimed with an atomic lock so two workers never send it twice. Each feature ships in dry run behind its own switch.

## Quality gate

- Unit tests for the library, the intake and the digest.
- Browser QA suites that run the real widget against a fake Grist server in Chromium and WebKit at 1280, 990 and 390 pixels wide.
- Two pull request checks: one fails when code changes without a test, one fails a feature or fix branch whose spec did not change.
- CI (GitHub Actions) runs the unit tests and both checks on every pull request. The browser suites need Playwright and run on the developer machine before each release.
