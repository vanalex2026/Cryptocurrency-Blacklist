# Crypto Blacklist Graph Tracker - Learning and Build Roadmap

Goal: Go from fresher to building and deploying an open-source website that visualizes a graph of high-risk Bitcoin wallets (stolen funds, blacklist/sanctions, money laundering, terrorism-related activity) and their related wallets.

---

## 1) What you will learn

After this roadmap, you will be able to:

- Use Git/GitHub with a professional workflow (branches, PRs, issues, releases).
- Build a fullstack web app with APIs, databases, and graph visualization.
- Read and process blockchain/risk-label data from multiple sources.
- Package the app with Docker so others can clone and run it easily.
- Deploy production to cloud platforms (Vercel/Render/Fly + managed DBs).
- Write open-source documentation so contributors can onboard quickly.

---

## 2) Product vision (MVP)

### Core user stories

- I enter a Bitcoin address.
- The system shows a center node and related wallets up to N hops.
- Each node has risk labels (if available): stolen, sanctions, mixer, scam, unknown.
- I can filter by risk type, depth, and transaction time.
- I can open a wallet detail page: risk summary, links, and update history.

### Legal and ethical notes (very important)

- Always include a disclaimer: "This information is for reference only and is not a legal conclusion."
- Store data source and timestamp for every label.
- Avoid absolute claims like "this wallet is criminal"; use wording such as "risk-tagged by source."
- Provide a way to report and correct wrong labels.

---

## 3) Recommended tech stack (easy to learn + deploy)

Suggested stack for a fresher:

- Frontend: Next.js + TypeScript + TailwindCSS.
- Backend API: Next.js Route Handlers (or FastAPI if you prefer Python).
- Database:
  - Postgres (store users, labels, metadata),
  - Neo4j (store wallet-transaction graph for fast traversal queries).
- Graph UI: React Flow or Cytoscape.js.
- Queue/cron (later): BullMQ/Redis or GitHub Actions cron.
- Container: Docker + Docker Compose.
- CI/CD: GitHub Actions.

If you want to simplify at first: use only Postgres (edge tables) + client-side graph rendering, then upgrade to Neo4j later.

---

## 4) Learning + practice roadmap (12 weeks)

## Phase 0 (Day 1-2): Foundation setup

Learn:
- Basic terminal usage, Git fundamentals, HTTP/API basics.
- Docker fundamentals (`Dockerfile`, `docker compose`, volumes, env vars).

Practice:
- Create GitHub repo `crypto-risk-graph`.
- Add issue templates and PR templates.
- Create branch `setup/project-bootstrap`.

Deliverable:
- Public repo with `README`, `LICENSE` (MIT/Apache-2.0), and `.gitignore`.

---

## Phase 1 (Week 1-2): Frontend + backend skeleton

Learn:
- TypeScript fundamentals.
- Next.js App Router.
- REST API basics, status codes, and validation.

Practice:
- Scaffold a Next.js project.
- Create pages:
  - `/` (search address),
  - `/graph/[address]`,
  - `/wallet/[address]`.
- Create mock API `/api/graph?address=...`.

Deliverable:
- App runs locally.
- Basic API tests are in place.

---

## Phase 2 (Week 3-4): Data model + graph rendering

Learn:
- Modeling graph data: Node, Edge, RiskLabel, Source.
- Depth traversal querying (BFS concept).

Practice:
- Define schema:
  - `wallets`,
  - `relations`,
  - `risk_labels`,
  - `label_sources`.
- Render graph with risk-based node colors.
- Add filters: risk type + max depth.

Deliverable:
- Working graph demo from sample JSON data.

---

## Phase 3 (Week 5-6): Real data ingestion

Learn:
- ETL basics (Extract-Transform-Load).
- Data quality: duplicate, conflict labels, stale data.

Practice:
- Write ingest scripts from 1-2 open data sources.
- Normalize risk labels into one common taxonomy.
- Store `source`, `confidence`, and `updated_at`.

Deliverable:
- Daily import cron (can be done via GitHub Actions).

---

## Phase 4 (Week 7-8): Search, performance, and UX

Learn:
- DB indexing.
- Pagination + caching.
- Basic security headers.

Practice:
- Optimize graph query APIs.
- Add loading state, empty state, and error state.
- Add audit logs for query actions and timestamps.

Deliverable:
- App remains stable with larger datasets.

---

## Phase 5 (Week 9-10): Docker + deploy + CI/CD

Learn:
- Docker multi-stage build.
- Environment variables and secrets.
- CI pipeline with tests + lint + build.

Practice:
- Create:
  - `Dockerfile`,
  - `docker-compose.yml`,
  - `.env.example`.
- Add `Makefile` or scripts:
  - `make up`,
  - `make test`,
  - `make down`.
- Deploy:
  - Frontend/API: Vercel or Render,
  - DB: Neon (Postgres), AuraDB (Neo4j), or other managed alternatives.

Deliverable:
- Other developers can clone and run the app with `docker compose up`.

---

## Phase 6 (Week 11-12): Open-source readiness

Learn:
- Contribution workflow.
- Semantic versioning + changelog.
- Security policy and issue triage.

Practice:
- Add these files:
  - `CONTRIBUTING.md`,
  - `CODE_OF_CONDUCT.md`,
  - `SECURITY.md`,
  - `docs/ARCHITECTURE.md`.
- Add issue labels (`good first issue`, `help wanted`).
- Publish roadmap on GitHub Projects.

Deliverable:
- Repo is in "contributor-ready" state.

---

## 5) Feature backlog by priority

P0 (must-have):
- Search wallet + graph display.
- Risk labels + source attribution.
- Docker run one-command.
- README setup ro rang.

P1 (should-have):
- Multi-hop traversal control.
- Filter by risk/time.
- Export graph JSON/CSV.

P2 (expansion):
- Alerts for wallet watchlists.
- Multi-chain support (Ethereum, Tron...).
- ML risk scoring.

---

## 6) Skills checklist (track weekly)

### Group A - Foundation
- [ ] Git/GitHub workflow (branches, PRs, basic rebase).
- [ ] TypeScript fundamentals.
- [ ] HTTP + REST + JSON schema validation.
- [ ] Basic SQL + indexing.

### Group B - Product Engineering
- [ ] Next.js routing, data fetching, API handlers.
- [ ] Graph visualization library usage.
- [ ] Basic error handling + logging + monitoring.
- [ ] Basic authentication (if private features are needed).

### Group C - Data and blockchain
- [ ] Blockchain transaction model (Bitcoin inputs/outputs).
- [ ] Risk labeling model + source reliability.
- [ ] Basic ETL pipeline + cron jobs.

### Group D - DevOps and release
- [ ] Dockerfile + docker compose.
- [ ] CI/CD with GitHub Actions.
- [ ] Deploy + domain + env management.
- [ ] Open-source docs and contributor experience.

---

## 7) Daily learning plan (2-3 hours/day)

- 45 minutes: focused theory (docs/chapters).
- 90 minutes: direct coding on the project.
- 15 minutes: write "what I learned today."
- 15 minutes: commit + push + open next issue.

Golden rules:
- Every study session should end with at least one small commit.
- Every major feature should have an issue + clear PR description.
- If blocked for more than 45 minutes, document blocker in issue first.

---

## 8) Repo structure you can use now

```
crypto-risk-graph/
  app/                 # Next.js App Router
  src/
    components/
    lib/
    services/
  scripts/             # Ingestion scripts
  data/                # Seed sample data
  docs/
    ARCHITECTURE.md
    DATA-SOURCES.md
  docker/
  Dockerfile
  docker-compose.yml
  .env.example
  README.md
  ROADMAP.md
```

---

## 9) Definition of Done for each milestone

A milestone is considered complete when:

- Feature runs locally via Docker.
- Basic tests pass.
- README is updated with usage instructions.
- PR includes screenshot/GIF demo.
- Merged to `main` via PR (no direct push).

---

## 10) Learning resources to start now

- Git/GitHub: Atlassian Git Tutorials, GitHub Skills.
- Next.js: official Next.js docs.
- TypeScript: TypeScript Handbook.
- Docker: Docker getting started + compose docs.
- Neo4j: Neo4j GraphAcademy (intro).
- Bitcoin data model: bitcoin developer docs + UTXO overview.

Tip for freshers: pick one stack and stay consistent; avoid switching frameworks too often.

---

## 11) Action plan for your first 7 days (start now)

Day 1:
- Create repo, README, ROADMAP, license, and project board.

Day 2:
- Scaffold Next.js + TypeScript + Tailwind.

Day 3:
- Build mock graph API + search page.

Day 4:
- Render graph from sample data.

Day 5:
- Create initial DB schema + store labels.

Day 6:
- Dockerize app + local DB with Compose.

Day 7:
- Write setup guide and create release `v0.1.0`.

---

If you follow this roadmap consistently, within 8-12 weeks you will have a real open-source project that others can clone, run with Docker, and deploy publicly.
