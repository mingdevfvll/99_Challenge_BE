# 99Tech Code Challenge #1 — Backend submission

**This document is the backend-facing entry point for the repository.** It describes three independent exercises aimed at server-side engineering and API-oriented work: algorithmic JavaScript (Problem 4), a production-style CRUD API and supporting stack (Problem 5), and a written backend architecture specification for an API service module (Problem 6). Use it as the map to source code, API docs, and design notes under `src/`.

If you fork this repository, your solutions may be publicly linked to the upstream challenge repo. Please submit your application with the solutions attached or linked.

You should still **attempt every problem at a minimum**, even if you do not reach a fully working solution.

---

## Submission

You may provide a link to an online repository, attach the solution with your application, or use whichever method you prefer, as long as reviewers can **inspect your work without friction**.

---

## Repository overview

This repository contains **three standalone problems**, each under its own folder in `src/`. Dependencies and scripts are **per problem** (there is no single root `package.json`); install and run instructions live in each problem’s README.

**How to navigate**

1. Use the folder diagram below to locate code and backend documentation.
2. Open the matching section under [Problems](#problems) for direct links to each folder and README.
3. Follow the nested `README.md` files under `src/problemN/` for detailed layout, API behaviour, and verification steps.

### Quick links

| Problem | Title | Folder |
|--------|--------|--------|
| **4** | Problem 4: Three ways to sum to n | [`src/problem4/`](src/problem4/) |
| **5** | Problem 5: A Crude Server | [`src/problem5/`](src/problem5/) |
| **6** | Problem 6: Architecture | [`src/problem6/`](src/problem6/) |

### Folder structure

```
99_Challenge_BE/
├── readme.md                 ← Backend documentation index (this file)
└── src/
    ├── problem4/             ← Problem 4: Three ways to sum to n
    │   ├── README.md         ← Three implementations, how to run tests
    │   ├── sum_to_n_a.js
    │   ├── sum_to_n_b.js
    │   ├── sum_to_n_c.js
    │   ├── my-notes.md
    │   └── tests/
    │       ├── sum_to_n_a.test.js
    │       ├── sum_to_n_b.test.js
    │       └── sum_to_n_c.test.js
    │
    ├── problem5/             ← Problem 5: A Crude Server (primary backend deliverable)
    │   ├── README.md         ← Docker quick start, layout, verification
    │   ├── .env.example
    │   ├── docker-compose.yml
    │   ├── docker-compose.test.yml
    │   ├── api/              ← Express + TypeScript + Prisma (REST API)
    │   │   └── README.md
    │   ├── web/              ← Next.js admin UI (optional consumer of the API)
    │   │   └── README.md
    │   └── docs/             ← Implementation plan, architecture, API spec, runbook, …
    │
    └── problem6/             ← Problem 6: Architecture (backend module specification)
        ├── README.md         ← Scoreboard-style API/WebSocket/security specification
        └── my-notes.md
```

---

## Problems

### [Problem 4: Three ways to sum to n](src/problem4/README.md)

**Focus (backend foundations):** Three **distinct** JavaScript implementations of a function that sums `1 + 2 + … + n` — useful as a small algorithmic baseline before the server exercises.

**What to do**

- Read [`src/problem4/README.md`](src/problem4/README.md) for approach notes and file layout.
- Implement or verify `sum_to_n_a`, `sum_to_n_b`, and `sum_to_n_c` under [`src/problem4/`](src/problem4/).
- Run the test scripts from the repository root as documented (for example `node src/problem4/tests/sum_to_n_a.test.js`, and likewise for `b` and `c`).

---

### [Problem 5: A Crude Server](src/problem5/README.md)

**Focus (backend deliverable):** A CRUD **HTTP API** built with Express and TypeScript, with persistence, operational docs, and a local runnable stack. This folder is the main **backend** artifact: the `api/` service, OpenAPI-style documentation, Docker Compose, Redis usage, and ADR-style docs under `docs/`. A Next.js admin UI under `web/` exists as a thin client on top of the API.

**What to do**

- Start from [`src/problem5/README.md`](src/problem5/README.md) (quick start: copy `.env`, run `docker compose up --build`).
- **API / server:** [`src/problem5/api/README.md`](src/problem5/api/README.md). **Web client (optional):** [`src/problem5/web/README.md`](src/problem5/web/README.md).
- Design and operations deep dive: [`src/problem5/docs/00-implementation-plan.md`](src/problem5/docs/00-implementation-plan.md) and the rest of [`src/problem5/docs/`](src/problem5/docs/).

---

### [Problem 6: Architecture](src/problem6/README.md)

**Focus (backend specification):** A written **specification** for a module on the API service (application server): README content, execution-flow diagram, and improvement notes intended for a backend engineering team to implement — covering real-time scoreboard behaviour, score-update integrity, and API/WebSocket concerns.

![Problem 6 — Architecture (scoreboard service flow)](docs/images/prob_6.png)

**What to do**

- Read the full specification in [`src/problem6/README.md`](src/problem6/README.md).
- See [`src/problem6/my-notes.md`](src/problem6/my-notes.md) for supplementary notes if present.

---

Author: Ming Ng (mingdevfvll@gmail.com) — Last updated: 11 May 2026
