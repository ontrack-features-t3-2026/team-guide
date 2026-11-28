# Setting up OnTrack locally

This takes you from nothing to OnTrack running at http://localhost:4200. Allow about **1 hour** the first time. Most of it is downloading and waiting.

If something goes wrong, check [TROUBLESHOOTING.md](TROUBLESHOOTING.md) first.

## 1. Check your access

Accept the invite to the **`ontrack-features-t3-2026`** GitHub organisation (check your email or https://github.com/orgs/ontrack-features-t3-2026). Then make sure these three pages open:

- https://github.com/ontrack-features-t3-2026/doubtfire-deploy
- https://github.com/ontrack-features-t3-2026/doubtfire-api
- https://github.com/ontrack-features-t3-2026/doubtfire-web

Can't see them? Message the team lead on Teams with your GitHub username and a screenshot.

## 2. Install the tools

| Tool | Notes |
|---|---|
| [Git](https://git-scm.com/downloads) | Check with `git --version`. |
| [Docker Desktop](https://www.docker.com/products/docker-desktop/) | **Settings → Resources → Memory: at least 6 GB.** Less than that and the web app crashes while building. |
| [VS Code](https://code.visualstudio.com/) | Plus the **Dev Containers** extension (`ms-vscode-remote.remote-containers`). |
| [GitHub CLI](https://cli.github.com/) (optional) | Makes signing in to GitHub from the terminal easier: `gh auth login`. |

You **don't** need Ruby, Node or MariaDB on your computer. They all run inside Docker.

**Windows:** use Docker Desktop with the WSL 2 backend, and clone the repos *inside* your WSL home folder (e.g. `~/ontrack`), not under `C:\`. File watching and performance are much better there.

## 3. Clone the code

```bash
mkdir -p ~/ontrack && cd ~/ontrack
git clone --recurse-submodules -b 11.1.x \
  https://github.com/ontrack-features-t3-2026/doubtfire-deploy.git
cd doubtfire-deploy
```

`doubtfire-deploy` holds the other two repos as **submodules** (repos inside a repo), so you get all three in one go:

```
doubtfire-deploy/
├── doubtfire-api/   ← backend (Rails)
└── doubtfire-web/   ← frontend (Angular)
```

Submodules start on a fixed commit, not a branch. Put both on the team branch:

```bash
git -C doubtfire-api switch 11.1.x
git -C doubtfire-web switch 11.1.x
```

Set your name for commits, in each repo you'll commit to:

```bash
git -C doubtfire-api config user.name "<your GitHub username>"
git -C doubtfire-api config user.email "<your email>"
git -C doubtfire-web config user.name "<your GitHub username>"
git -C doubtfire-web config user.email "<your email>"
```

## 4. Start the dev container

> **Known issue (until backlog B-01 is merged):** the first-time setup stops with `No such file or directory … TaskFiles/1.1P.pdf`. The fix is in [TROUBLESHOOTING.md](TROUBLESHOOTING.md#setup-and-docker). It takes a minute.


1. Open Docker Desktop and wait until it says it's running.
2. In VS Code: **File → Open Folder → `doubtfire-deploy`**.
3. Click **"Reopen in Container"** when it pops up. If it doesn't, press F1 → *Dev Containers: Reopen in Container*.
4. Wait. The first time it:
   - downloads the images;
   - installs Ruby gems;
   - creates the database and fills it with test data. The test-data step prints "Simulating sign off… this may take a while"; you can keep going while it runs.

   This is a one-off. Later starts take a minute.
5. Three terminals then open on their own and start the servers:
   - **Serve web frontend:** `npm install` + Angular, the slowest. Wait for "Application bundle generation complete".
   - **Serve Rails API:** the backend.
   - **Run Sidekiq:** background jobs.

## 5. Check it works

- Open http://localhost:4200. You should see the OnTrack sign-in page.
- Sign in with a test account. The password is `password` for all of them.

| Username | Role |
|---|---|
| `student_1` | Student |
| `atutor` | Tutor |
| `aconvenor` | Unit convenor (unit chair) |
| `aadmin` | Administrator |

- The API docs are at http://localhost:3000/api/docs/.

It works when you can sign in as `student_1` and open a unit.

## 6. Daily use

- **Starting:** open Docker Desktop, open `doubtfire-deploy` in VS Code, then "Reopen in Container". The servers start automatically.
- **Editing:** edit files normally. The web app reloads in the browser when you save. Rails picks up code changes on the next request.
- **After pulling new code:** you may need to run these in the matching folder, in a VS Code terminal *inside* the container.

  | If this changed | Run | Where |
  |---|---|---|
  | `db/migrate/` (API) | `bundle exec rails db:migrate` | `doubtfire-api/` |
  | `Gemfile` (API) | `bundle install`, then restart the "Serve Rails API" terminal | `doubtfire-api/` |
  | `package.json` (web) | `npm install -f`, then restart the "Serve web frontend" terminal | `doubtfire-web/` |

- **Stopping:** close VS Code. That stops the containers. Your database data is kept.

Next: read [CONTRIBUTING.md](CONTRIBUTING.md) before making your first change.
