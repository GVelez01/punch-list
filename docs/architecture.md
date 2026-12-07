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
    PX[Node proxy: Google sign-in, health checks]
    W[Custom widget, vanilla JS]
    CV[Client page]
  end

  G[(Grist: tables, formulas, access rules)]

  subgraph Jobs["Scheduled jobs (Python)"]
    IN[Intake: email, Slack, meeting notes]
    DG[Daily digest]
    AL[FIRE alerts]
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
  G --> AL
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

## Quality gate

- Unit tests for the library, the intake and the digest.
- Browser QA suites that run the real widget against a fake Grist server in Chromium and WebKit at 1280, 990 and 390 pixels wide.
- Two pull request checks: one fails when code changes without a test, one fails a feature or fix branch whose spec did not change.
- CI (GitHub Actions) runs the unit tests and both checks on every pull request. The browser suites need Playwright and run on the developer machine before each release.
