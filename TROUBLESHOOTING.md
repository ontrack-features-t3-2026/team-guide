# Troubleshooting

Find your symptom, try the fix. Still stuck after 30 minutes? Post in the team chat with the **exact error text** and **what you ran**.

## Setup and Docker

**"Reopen in Container" never appears or fails straight away**
- Is Docker Desktop running? Wait for "Engine running".
- Is the Dev Containers extension installed?
- Are you in the `doubtfire-deploy` folder, not `doubtfire-api` or `doubtfire-web`?

**"port is already allocated" (3000, 4200 or 9876)**
Another copy is already running. Run `docker ps` and look for `1-formatif-dev-container`, then `docker restart 1-formatif-dev-container` and reopen in VS Code. Also check you don't have something else on port 3000 or 4200.

**`doubtfire-api` or `doubtfire-web` folders are empty**
You cloned without submodules. From `doubtfire-deploy`, run:
```bash
git submodule update --init doubtfire-api doubtfire-web
```

**Setup stops with `No such file or directory` … `TaskFiles/1.1P.pdf`**
A bug in doubtfire-lms `11.1.x` (backlog B-01): importing task files from a zip saves them to the wrong folder. Until our fix is merged into `11.1.x`, change line 2808 of `doubtfire-api/app/models/unit.rb` to:
```ruby
file.extract("#{FileHelper.sanitized_filename(td.abbreviation)}#{File.extname(file.name)}", destination_directory: task_path) { true }
```
Then reset the database (below). Don't commit that change on your own branch.

**Setup says "Table … already exists", or the test data is half there**
Reset the database. In a container terminal, from `doubtfire-api` (takes 10–20 minutes):
```bash
bundle exec rake db:drop && bundle exec rake db:populate && bundle exec rake db:simulate_signoff
```

**Windows: everything is very slow, or file changes aren't noticed**
Move the clone inside WSL (`\\wsl$\Ubuntu\home\<you>\ontrack`) and open it from there with VS Code's WSL extension.

## Web app (Angular, port 4200)

**The web terminal stops with `exit code 137`, "Killed", or "JavaScript heap out of memory"**
Docker ran out of memory. It often happens on the first page load, while Angular bundles its dependencies. In Docker Desktop, go to Settings → Resources and set Memory to **6 GB or more**, apply, and reopen the container. On a machine with 8 GB total, use the lower-memory start command instead (in a terminal inside the container, from `doubtfire-web`):
```bash
NODE_OPTIONS=--max_old_space_size=2048 npx ng serve --configuration docker --proxy-config proxy.conf.json --host 0.0.0.0 --poll=2000
```

**localhost:4200 doesn't load**
The first build takes several minutes. Wait for "Application bundle generation complete" in the *Serve web frontend* terminal.

**The page loads but signing in fails, or every request errors**
The API isn't running. Check the *Serve Rails API* terminal, and that http://localhost:3000/api/docs/ opens.

**`node_modules` is empty on my computer**
That's normal. It lives inside Docker, not in your folder.

## API (Rails, port 3000)

**"A server is already running" / `server.pid`**
A previous Rails didn't shut down cleanly. In a container terminal, run `ps aux | grep puma`. If nothing is running, delete `doubtfire-api/tmp/pids/server.pid` and start again.

**"Migrations are pending"**
Run `bundle exec rails db:migrate` in `doubtfire-api`.

**"Required ruby-3.4.10 is not installed"**
Harmless warning from RVM. Ignore it. Ruby 3.4.10 is what's actually running.

**`/api/settings` returns 419 when signed out**
That's intentional; it needs a login. Signed-out pages use `/api/settings/public`.

**Running the API tests wiped my test data**
The tests use the same database as development. Reset it with the command under *Setup says "Table … already exists"* above. While developing, run only the test files you need.

## Git

**`git push` is rejected for `11.1.x`**
That's expected: it's protected. Push your **own** branch and open a PR. See [CONTRIBUTING.md](CONTRIBUTING.md).

**My PR shows hundreds of unrelated changes**
The base branch is wrong. GitHub may have picked `thoth-tech`. Edit the PR and set the base to `ontrack-features-t3-2026` / `11.1.x`.

**"detached HEAD" in `doubtfire-api` or `doubtfire-web`**
Submodules start like that. Run `git switch 11.1.x`, or switch to your own branch.

**The commit is blocked by a commitlint or husky error**
Your commit message must follow the format `type(area): message`, e.g. `fix(web): handle empty list`. If the hook itself can't run on your computer, commit from a terminal inside the container.

## Features

**Peer progress always says "unavailable"**
Expected with the test data:
- It's turned off per unit by default (`peer_progress_enabled`).
- It needs 21 or more classmates, and the test units are smaller.
- The numbers only update when the nightly job runs.

Ask the lead for the steps to seed a bigger unit and run the job by hand.

**Emails don't arrive**
Local email isn't sent anywhere real. In the dev container, Rails writes each email as a file under `doubtfire-api/tmp/mails/`.
