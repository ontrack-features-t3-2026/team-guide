# AGENTS.md — OnTrack T3 2026 (Features team)

Instructions for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working on OnTrack with the T3 2026 Features team. Humans can read it too, but [README.md](README.md) is the human starting point.

**Read this whole file before running commands or editing code.**

---

## 1. What OnTrack is

OnTrack (codename **Doubtfire**) is Deakin's learning management tool:
- students submit tasks and read feedback;
- tutors assess work;
- unit chairs manage units.

It's split across three repositories that run together:

| Repo | What it is | Tech | Port |
|---|---|---|---|
| `doubtfire-api` | Backend: REST API, database models, permissions, background jobs | Ruby 3.4, Rails 8, Grape API, MariaDB, Redis + Sidekiq | 3000 |
| `doubtfire-web` | Frontend: what users see | Angular 22, TypeScript, Vitest. A few legacy CoffeeScript files remain in `src/app/visualisations` | 4200 |
| `doubtfire-deploy` | Glue: the dev container, Docker Compose files, deployment config. Holds api and web as **git submodules** | Docker, Docker Compose, shell | – |

**How they connect:**
1. The browser loads Angular from `:4200`.
2. Angular's dev server proxies every `/api/...` call to Rails on `:3000` (`doubtfire-web/proxy.conf.json`).
3. Rails talks to MariaDB (host `dev-db`) and queues slow jobs in Redis.
4. Sidekiq runs those jobs: emails, notifications, PDF generation, peer-progress aggregation.
5. For PDFs and plagiarism checks, Rails runs `docker exec` into the `texlive` and `jplag` containers through the mounted Docker socket.

## 2. Where the code lives (GitHub)

| Remote | URL pattern | Use |
|---|---|---|
| **Team org (default)** | `github.com/ontrack-features-t3-2026/<repo>` | All team work. Branch from and PR into **`11.1.x`**. |
| Company | `github.com/thoth-tech/<repo>` | Thoth Tech's repos. Finished features go here as PRs. The team lead opens these. |
| Open-source upstream | `github.com/doubtfire-lms/<repo>` | Original project. Don't open PRs here. |

**`11.1.x`** is the team's integration branch in all three repos:
- **api, web and deploy:** doubtfire-lms `11.1.x`, the version Deakin runs. **T2's work is not on it.**
- **deploy:** `.gitmodules` points api and web at the team organisation.

**`t2-reference`** holds T2 2026's work (thoth-tech `11.0.x` plus T2's PRs). It's locked and read-only. T2 features are reviewed there and ported onto `11.1.x` one at a time; see [FEATURE-REVIEW.md](FEATURE-REVIEW.md).

It's protected: PR required, 1 approval, only the lead merges, no direct pushes, no force-pushes. **Never push to `11.1.x` and never force-push shared branches.**

## 3. Folder layout on disk

The api and web repos sit **inside** the deploy repo as submodules. The dev container mounts the deploy folder as `/workspace`, and everything runs from there.

```
<your-folder>/doubtfire-deploy/          → /workspace           (in the container)
├── .devcontainer/                        dev container: compose file, env, setup scripts
│   ├── devcontainer.json                 VS Code reads this ("Reopen in Container")
│   ├── docker-compose.yml                6 containers, networks, volumes
│   ├── devcontainer.env                  env vars (DB, Redis, feature config)
│   ├── post_create.sh / post_start.sh    one-time setup / every start
│   └── setup_formatif_db.sh              bundle install + db:populate + simulate_signoff
├── .vscode/tasks.json                    auto-starts web, api and sidekiq when the folder opens
├── doubtfire-api/                        → /workspace/doubtfire-api
├── doubtfire-web/                        → /workspace/doubtfire-web
├── doubtfire-lti/, doubtfire-overseer/   not needed for Features work
└── development/, production/, public-demo/   other compose setups (demo, prod). Not the dev path.
```

### Where to look in each repo

**doubtfire-api**
- `app/api/` — Grape endpoints, one file per area (e.g. `peer_progress_api.rb`). Mounted in `app/api/api_root.rb`.
- `app/api/entities/` — JSON shapes returned by endpoints.
- `app/models/` — ActiveRecord models. `app/services/` — business logic.
- `app/sidekiq/` — background jobs. Their schedules are in `config/schedule.yml`.
- `db/migrate/` — migrations. `db/schema.rb` is generated.
- `test/` — Minitest: `test/api`, `test/models`, `test/services`, `test/sidekiq`. Factories are in `test/factories`.
- `docs/` — feature docs (e.g. `docs/peer-progress-api.md`).

**doubtfire-web**
- `src/app/api/models/` — client models. `src/app/api/services/` — HTTP services (one per resource).
- `src/app/<area>/` — feature components: `projects/`, `units/`, `tasks/`, `common/`, `dashboard/`, `home/`.
- `src/app/doubtfire-angular.module.ts` — component registration. `src/app/app.routes.ts` — routes.
- `src/app/demo/` — demo-mode fixtures and controls. **Never let demo data reach a production build.**
- Specs sit beside components as `*.spec.ts`.
- `docs/` — feature handovers (e.g. `docs/ppi-f02-unit-summary-handover.md`).

## 4. Setting up locally

Needs: Git, Docker Desktop (give it **at least 6 GB of memory**, Settings → Resources), and VS Code with the Dev Containers extension. Ruby and Node are **not** needed on the host; they're inside the container.

```bash
git clone --recurse-submodules -b 11.1.x \
  https://github.com/ontrack-features-t3-2026/doubtfire-deploy.git
cd doubtfire-deploy

# Submodules check out at a pinned commit (detached HEAD). Put both on the team branch:
git -C doubtfire-api switch 11.1.x
git -C doubtfire-web switch 11.1.x
```

Then either:

- **VS Code (normal path):** open the `doubtfire-deploy` folder → "Reopen in Container".
  - The first build takes 20–40 minutes: it pulls images, runs `bundle install`, creates the database and fills it with test data.
  - When it's done, `.vscode/tasks.json` starts the web app, API and Sidekiq in three terminals.
- **Without VS Code (agents / CLI):** start the containers, run the setup scripts once, then start the servers by hand.
  ```bash
  docker compose -p doubtfire-deploy_devcontainer -f .devcontainer/docker-compose.yml up -d
  C=1-formatif-dev-container
  docker exec -u vscode $C /workspace/.devcontainer/post_create.sh   # first time only, slow
  docker exec -u vscode $C /workspace/.devcontainer/post_start.sh
  ```
  The commands to start the servers by hand are in §6.

### After a branch switch or pull
- **New migrations:** `bundle exec rails db:migrate` in the API.
- **Gemfile changed:** `bundle install`.
- **package.json changed:** `npm install -f` in web.

### Check it works
- http://localhost:4200 loads the sign-in page.
- http://localhost:3000/api/docs/ returns 200.
- Test logins: `aadmin`, `aconvenor`, `atutor`, `student_1`. Password: `password`.

## 5. Containers (all on one Docker Compose project)

| Container | Role | Notes |
|---|---|---|
| `1-formatif-dev-container` | **Runs our code:** Rails, Sidekiq, Angular | `/workspace` = the deploy folder (live bind mount) |
| `doubtfire-dev-db` | MariaDB | Reached as `dev-db:3306` on the internal network. Not published to the host. |
| `doubtfire-redis-sidekiq` | Redis job queue | |
| `1-formatif-texlive-container` | LaTeX → PDF | Idle (`sleep infinity`) until Rails `docker exec`s into it |
| `jplag` | Plagiarism checks | `network_mode: none`. Works through shared volumes only. |
| `doubtfire-overseer` | Volume holder | |

`node_modules`, Ruby gems, the database and student uploads live in **Docker volumes**, not on the host. An empty `doubtfire-web/node_modules` on the host is normal.

## 6. Running things inside the container

Run commands as user `vscode`, through a login shell (`bash -lc`) so Ruby and Node are on the PATH:

```bash
C=1-formatif-dev-container
api() { docker exec -u vscode -w /workspace/doubtfire-api $C bash -lc "$*"; }
web() { docker exec -u vscode -w /workspace/doubtfire-web $C bash -lc "$*"; }
```

| Task | Command |
|---|---|
| Rails console / one-off script | `api 'bundle exec rails runner "puts Unit.count"'` |
| Run migrations | `api 'bundle exec rails db:migrate'` |
| API tests (one file) | `api 'bundle exec rails test test/api/peer_progress_api_test.rb'` |
| API lint | `api 'bundle exec rubocop <files>'` |
| Web tests | `web 'npm run test:ci'` |
| Web lint | `web 'npm run lint'` |
| Web production build | `web 'npm run build'` |

### Starting servers by hand

```bash
docker exec -d -u vscode -w /workspace/doubtfire-api $C bash -lc 'bundle exec rails s -b 0.0.0.0 -P /workspace/tmp/rails-server.pid > /workspace/tmp/api.log 2>&1'
docker exec -d -u vscode -w /workspace/doubtfire-api $C bash -lc 'bundle exec sidekiq > /workspace/tmp/sidekiq.log 2>&1'
docker exec -d -u vscode -w /workspace/doubtfire-web $C bash -lc 'NG_FORCE_TTY=false NODE_OPTIONS=--max_old_space_size=2560 npx ng serve --poll=2000 --configuration $NODE_ENV --proxy-config proxy.conf.json --host 0.0.0.0 > /workspace/tmp/web.log 2>&1'
```

- **Logs:** `/workspace/tmp/api.log`, `sidekiq.log` and `web.log` inside the container.
- **A full web rebuild** of the bundle takes several minutes. Wait for "Application bundle generation complete".

### Stopping servers
Kill by PID:

```bash
docker exec $C bash -c 'for p in $(pgrep -f "puma|sidekiq|ng serve"); do kill $p; done'
```

**Don't** run `pkill -f "<pattern>"` inside `bash -c "...<pattern>..."`: the pattern matches the shell's own command line, so it kills itself before reaching the servers.

## 7. Known pitfalls (read before debugging)

- **Angular exits with code 137** means it ran out of memory.
  - `npm start` asks for a 4096 MB heap. On a Docker VM with under about 5 GB, use `NODE_OPTIONS=--max_old_space_size=2560`, or give Docker more memory.
- **API tests share the dev database.** `devcontainer.env` sets `DF_TEST_DB_DATABASE=doubtfire-dev`, so the full API suite can wipe your seeded dev data.
  - Run single test files while developing.
  - Re-seed afterwards with `bundle exec rake db:populate` if needed.
  - Not yet verified on 11.1.x: whether the suite needs a separate test DB.
- **"Required ruby-3.4.10 is not installed"** comes from RVM and is harmless. The container's active Ruby is 3.4.10.
- **`/api/settings` returns 419 when signed out.** That's intended (T2 security change). Public settings are at `/api/settings/public`.
- **Stale Rails PID file** ("A server is already running"): start with `-P /workspace/tmp/rails-server.pid`, or delete `doubtfire-api/tmp/pids/server.pid` once you've confirmed no server is running.
- **Host commit hooks:** web uses husky + commitlint. If `npx commitlint` can't install on the host, commit from inside the container, or install the dev dependencies on the host. **Don't** bypass hooks on commits that go into a PR.
- **macOS zsh** doesn't word-split `$var` in `for x in $var`. Use `bash -c` for scripted loops.
- **Peer progress shows "unavailable" locally.**
  - The privacy floor needs 21 or more peers, and the seeded units have at most 17 students.
  - It also needs `DF_PPI_MINIMUM_COHORT_SIZE` and `DF_PPI_STALE_AFTER_HOURS` (both in `devcontainer.env` on `t2-reference`; PPI isn't on `11.1.x` until it's ported).
  - The feature is off per unit: `units.peer_progress_enabled` defaults to false.

## 8. How to make a change

1. **Start from the latest team branch:**
   ```bash
   git fetch origin && git switch -c <type>/<short-description> origin/11.1.x
   ```
   - Branch types: `feature/`, `fix/`, `enhance/`, `looks/`, `quality/`, `doc/`, `config/`, `speed/`, `test/`.
   - If the change spans api and web, use the **same branch name in both**.
2. **Keep changes small** and inside the files your task needs. Follow the patterns in neighbouring files:
   - API: Grape endpoint style.
   - Web: most components are `standalone: false` and declared in `doubtfire-angular.module.ts`. Match that unless the area you're in is already standalone.
3. **Write or update tests** next to the change:
   - API: `test/...` with factories.
   - Web: `*.spec.ts`.
4. **Run before pushing:** the relevant API tests and RuboCop, or the web lint, the relevant tests and a build.
5. **Commit** with Conventional Commits, e.g. `feat(ppi): add unit summary endpoint` or `fix(web): handle empty cohort state`.
   - One logical change per commit.
   - **No AI co-author trailers** (`Co-Authored-By: Claude …` or similar).
   - Full rules: [skills/commit/SKILL.md](skills/commit/SKILL.md). Follow it for every commit.
6. **Open a PR into `11.1.x`** in the team organisation, using the PR template and [skills/pull-request/SKILL.md](skills/pull-request/SKILL.md). Link the api and web PRs to each other when a change spans both.
7. **Never:**
   - push to `11.1.x`, `t2-reference`, `11.0.x` or `main`;
   - force-push a shared branch;
   - merge your own PR;
   - open PRs to `thoth-tech` or `doubtfire-lms` without the lead's say-so.

Other team skills (TDD, debugging, handoff): [skills/README.md](skills/README.md). Bugs found along the way that are outside the task: suggest the user opens an issue ([ISSUES.md](ISSUES.md)) rather than fixing them in the same change.

## 9. Security and privacy rules

- Never commit secrets: passwords, API keys, VAPID private keys, `.env` files, TLS keys. The test values in `devcontainer.env` (`password`, `test-secret-key…`) are for local development only.
- Use synthetic data only. No real student names, IDs, marks, feedback or private calendar URLs in code, fixtures, screenshots or PR text.
- Every new API endpoint needs an **authorisation check**, and a test proving another user can't access the data.
- Peer-progress data must stay **anonymous and bucketed**:
  - never return peer identities or raw cohort counts;
  - work out the target grade on the server, never take it from the browser;
  - keep the small-cohort suppression.
- Demo or mock code must stay behind demo mode and never reach a production build.

## 10. Current focus (update as work moves)

- **Backlog:** see the team's Planner board and the "Features Team Backlog – T3 2026" doc. Ask the lead for links.
- **Now:** reviewing T2's features on `t2-reference` and porting the ones we keep onto `11.1.x`, one feature per PR. Follow [FEATURE-REVIEW.md](FEATURE-REVIEW.md).
- **Top priority: peer progress (PPI).** On `t2-reference`:
  - **Live:** the task-level indicator (`GET /api/projects/:id/task_def_id/:task_definition_id/peer_progress`) and the nightly `AggregatePeerProgressJob`.
  - **Demo-only:** the progress-dashboard unit summary and the burndown peer median. Design notes: `doubtfire-web/docs/ppi-f02-unit-summary-handover.md` on `t2-reference`.
- **Upstream:** thoth-tech has no `11.1.x` yet; the lead has asked the maintainers for one. Don't open PRs to thoth-tech. Don't delete a merged branch either: the lead sends each feature upstream from its own branch ([BRANCHES.md](BRANCHES.md#sending-work-upstream-to-thoth-tech)).
