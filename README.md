# Selah · صلة

Selah is a web platform for consulting firms and their clients. It follows each recommendation after delivery: who owns it, what they have to do, the evidence they send, and the consultant's review.

> Graduation project by a team of six, built for a Saudi consulting firm as the client. It uses sample data only and is still in development.

| Reviewing an action (Arabic) | Client home (Arabic) |
|---|---|
| ![A consultant reviewing an action and its evidence](docs/screenshots/shot-03-action-review-ar.png) | ![The home page of a client administrator](docs/screenshots/shot-02-client-admin-home-ar.png) |
| **Assistant with a cited source** | **Action page (English, dark mode)** |
| ![The assistant answering a question with a link to its source](docs/screenshots/shot-06-assistant-citation-ar.png) | ![An action page as its owner sees it](docs/screenshots/shot-07-owner-action-en-dark-768.png) |

Every company and person in the screenshots is made up.

## My part

I'm Fahad AlBassam, one of the six students. I worked on:

- much of the infrastructure
- the UI and UX design
- the workflow for each kind of user
- data security

With the team, I also worked on the AI assistant, the organisation structure and the permission matrix.

## What it does

- **Plan and follow-up:** findings, recommendations, actions, owners, due dates and reminders.
- **Evidence and review:** the client sends evidence, and a consultant accepts it or asks for changes. Some work needs a second sign-off.
- **A workspace for each role:** firm admin, consultants, client admin, client managers and action owners each see their own home page and tasks.
- **Permissions:** checked in the app and again in the database with row-level security.
- **Assistant:** answers questions in Arabic and English and links to its sources. It can run on a local model.
- **Organisation structure:** draft, publish and print a client's org chart.
- **Meetings, assessments, indicators and reports**, with Excel import and export and PDF reports.
- **Audit log** of important steps.
- **Arabic first**, right to left, with English and dark mode. It is designed for desktop and tablet.

## Built with

- **Web app:** Next.js, React, TypeScript, Tailwind CSS, shadcn/ui
- **Database:** PostgreSQL with pgvector, Drizzle ORM
- **Sign-in:** Better Auth, with two-factor sign-in
- **AI service:** Python, FastAPI, Ollama
- **Files:** S3-compatible storage (RustFS), ClamAV virus scanning, Gotenberg for PDFs
- **Tests and tools:** Vitest, Playwright, pytest, Docker Compose, GitHub Actions

## Run it

You need [Docker Desktop](https://www.docker.com/products/docker-desktop/) (running) and [Node.js 22.12 or newer](https://nodejs.org). Clone this repository, then run this from its main folder:

```sh
npm run dev:local
```

This starts the services, creates the local settings with random secrets, loads the sample data and prints the sample accounts. Open http://localhost:3000. Emails the app sends show up at http://localhost:8025.

This quick start leaves out the virus scanner, the assistant and two-factor sign-in. To add the scanner and the local AI (the first start downloads a few GB):

```sh
npm run dev:local -- --full
```

`npm run stop:local` stops everything. `npm run reset:local` also deletes the local sample data.

There is also a guided tour with more sample accounts: see [docs/walkthrough.md](docs/walkthrough.md).

To run the whole stack in Docker instead, copy `.env.example` to `.env`, fill in the values and run `docker compose up --build`.

## Tests

```sh
npm run test:all               # everything, about 30 minutes
npm run test:all -- --quick    # without the end-to-end tests
```

There are unit tests, database permission tests on a real PostgreSQL, upload scanning tests, AI service tests and end-to-end browser tests. GitHub Actions is set up to run all of them except the end-to-end tests.

## Folders

```
apps/web/      the web app: pages, API, database migrations and tests
services/ai/   the Python AI service
db/init/       database roles, created on first start
ops/           backup, restore and upgrade scripts
scripts/       local run and test commands
docs/          how it works, the rules, and the user handbook
```

Good places to start: [how it is built](docs/handoff.md), [who can see what](docs/authorization.md), [security](docs/security.md) and the [handbook](docs/handbook/en.md).

## What is not done yet

Selah has not been deployed or used with real client data. The full access check, an outside security test, accessibility checks and a legal review of the privacy texts are still to do. There is no phone layout.
