# Glossary

Words you'll see in OnTrack's code, docs and meetings.

## OnTrack (the product)

| Term | Meaning | In the code |
|---|---|---|
| **Unit** | A subject, e.g. COS20007 | `Unit` |
| **Project** | One student's enrolment in one unit, holding all their work for it | `Project` |
| **Task definition** | A task set by staff for a unit, e.g. "Pass Task 2.1" | `TaskDefinition` |
| **Task** | One student's attempt at one task definition | `Task` |
| **Task status** | Where a task is up to: not started, working on it, ready for feedback, discuss, complete, fix and resubmit… | `TaskStatus` |
| **Target grade** | The grade a student aims for (Pass, Credit, Distinction, High Distinction). It decides which tasks they need. | `project.target_grade` (0–3) |
| **Tutorial** | A class group with a tutor (not the onboarding tutorial) | `Tutorial` |
| **Convenor** | The unit chair: runs the unit | role `Convenor` |
| **Tutor** | Marks work and gives feedback | role `Tutor` |
| **Portfolio** | The student's final compiled PDF of their work | `portfolio_*` |
| **Burndown chart** | A chart of how much work a student has left over the trimester | `progress-burndown-chart` |
| **PPI** | Peer Progress Indicator: anonymous "how far are my classmates" figures | `peer_progress_*` |
| **CPD** | Cross-project dashboard: one view of tasks across all your units | `f-cross-dashboard` |
| **Unit Hub** | Per-unit announcements and sessions page | `unit_hub`, `/unit-hub` |
| **Webcal / ICS** | Calendar feed and download of due dates | `webcal`, `.ics` |
| **Overseer** | Automated checking of student code in throwaway containers | `overseer_*` |
| **JPlag** | The plagiarism (similarity) checker | `jplag` |

## Development

| Term | Meaning |
|---|---|
| **Doubtfire** | OnTrack's codename. The repos are `doubtfire-*`. |
| **Submodule** | A git repo inside another repo. `doubtfire-deploy` holds `doubtfire-api` and `doubtfire-web` this way. |
| **Dev container** | The Docker container VS Code opens your code inside, with Ruby and Node preinstalled |
| **Migration** (database) | A file in `doubtfire-api/db/migrate/` that changes the database structure. Run with `rails db:migrate`. |
| **Migration** (team) | The Migrations team's work: rewriting old AngularJS/CoffeeScript screens in modern Angular |
| **Grape** | The Ruby library the API endpoints are written with (`app/api/`) |
| **Entity** | Defines the JSON an API endpoint returns (`app/api/entities/`) |
| **Sidekiq** | Runs background jobs (`app/sidekiq/`) from a Redis queue |
| **Seed / populate** | Fill the local database with fake test data (`rake db:populate`) |
| **`11.1.x`** | Our team's shared branch. See [BRANCHES.md](BRANCHES.md). |
| **`t2-reference`** | Read-only branch with T2 2026's work, kept for reviewing and porting it. See [BRANCHES.md](BRANCHES.md). |
| **Upstream** | The repo ours came from: `thoth-tech`, and above that `doubtfire-lms` |
| **11.0.x** | Thoth Tech's current main branch, older than doubtfire-lms `11.1.x` |
| **T2 / T3** | Trimester 2 / 3. T2 2026 built most of the features we're continuing. |
