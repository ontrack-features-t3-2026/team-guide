# Reviewing and porting T2's features

Our team branch `11.1.x` is the latest doubtfire-lms code, the version Deakin runs. **T2 2026's work is not on it.** T2's work is on the read-only `t2-reference` branch, built on an older base (thoth-tech `11.0.x`, last synced in July).

So **each of us owns one feature area**: check whether T2's version works and is worth keeping, then bring the good parts onto `11.1.x` as normal PRs. We don't have to keep everything. doubtfire-lms has since built some of the same things (notifications, Word submissions), and where theirs is better we drop T2's.

## The areas

Each area lists the T2 PRs on Thoth Tech that hold its code, so you can read the description and the diff there.

| # | Area | API PRs | Web PRs | Where to look |
|---|---|---|---|---|
| 1 | **Peer progress (PPI) and cross-unit dashboard** | [#126](https://github.com/thoth-tech/doubtfire-api/pull/126) | [#542](https://github.com/thoth-tech/doubtfire-web/pull/542) | api `app/api/peer_progress_api.rb`, `app/services/peer_progress_*`; web `src/app/dashboard/f-cross-dashboard*` |
| 2 | **Notifications** (in-app, email, push, digest, staff attention) | [#122](https://github.com/thoth-tech/doubtfire-api/pull/122) | [#538](https://github.com/thoth-tech/doubtfire-web/pull/538) | api `notifications_api.rb`, `attention_api.rb`, `push_subscriptions_api.rb`, `send_digest_emails_job.rb`; web `src/app/common/notification*` |
| 3 | **Submissions and feedback** (processing, DOCX feedback, upload rules, celebrations) | [#123](https://github.com/thoth-tech/doubtfire-api/pull/123) | [#539](https://github.com/thoth-tech/doubtfire-web/pull/539), [#547](https://github.com/thoth-tech/doubtfire-web/pull/547) | api `app/api/submission/`, `file_helper.rb`; web `src/app/common/file-*` |
| 4 | **Unit Hub, calendar and Course Flow** (announcements, sessions, Teams sync, iCal, course planner) | [#124](https://github.com/thoth-tech/doubtfire-api/pull/124), [#125](https://github.com/thoth-tech/doubtfire-api/pull/125) | [#540](https://github.com/thoth-tech/doubtfire-web/pull/540), [#541](https://github.com/thoth-tech/doubtfire-web/pull/541), Course Flow in [#537](https://github.com/thoth-tech/doubtfire-web/pull/537) | api `unit_hub_api.rb`, `webcal*_api.rb`; web `src/app/unit-hub/` |
| 5 | **Theme, page redesign and dark mode** | | [#536](https://github.com/thoth-tech/doubtfire-web/pull/536), [#545](https://github.com/thoth-tech/doubtfire-web/pull/545), [#546](https://github.com/thoth-tech/doubtfire-web/pull/546) | every page, in light and dark |
| 6 | **Security, permissions and accessibility** | [#120](https://github.com/thoth-tech/doubtfire-api/pull/120), [#121](https://github.com/thoth-tech/doubtfire-api/pull/121) | [#535](https://github.com/thoth-tech/doubtfire-web/pull/535), [#543](https://github.com/thoth-tech/doubtfire-web/pull/543) | api `authentication_*`, `settings_public_api.rb`; web: keyboard and screen reader use |
| 7 | **Platform, shared UI and demo mode** | [#119](https://github.com/thoth-tech/doubtfire-api/pull/119), [#127](https://github.com/thoth-tech/doubtfire-api/pull/127) | [#534](https://github.com/thoth-tech/doubtfire-web/pull/534), [#537](https://github.com/thoth-tech/doubtfire-web/pull/537), [#544](https://github.com/thoth-tech/doubtfire-web/pull/544) | CI workflows, deploy [#43](https://github.com/thoth-tech/doubtfire-deploy/pull/43), `src/app/demo/` |

Areas 5 and 7 are the biggest (web #537 and #545 are over 25,000 lines each). For area 5, don't port the redesign wholesale: start from doubtfire-lms's UI and bring over only what the team agrees to keep.

On `t2-reference`, each T2 PR is one merge commit called `review: merge PR #<number>`. T2 also made a few final changes after those, in `bd8e372a` (api) and `179b22c21` (web). List them with:

```bash
git log --merges --first-parent --oneline origin/t2-reference
```

## How to review your area

### 1. Learn T2's version (about an hour)
- [ ] Read the PR descriptions linked above.
- [ ] Find the main files and skim them: endpoints, models, components.
- [ ] Write down, in a sentence each, what the feature is meant to do for a student, a tutor and a convenor.
- [ ] Check what doubtfire-lms `11.1.x` already has in the same area. Search the code on `11.1.x` for the same words (e.g. `notification`).

### 2. Use T2's version
Run the app with api and web on `t2-reference`, and sign in as each role it affects (password `password`): `student_1`, `atutor`, `aconvenor`, `aadmin`.
- [ ] The main path works from start to finish.
- [ ] Empty states: no tasks, no data, a brand new unit.
- [ ] Errors: bad input, a huge file, refreshing mid-way, the API stopped.
- [ ] Light and dark mode both look right.
- [ ] Usable with the keyboard only, and at phone width.

**Don't switch one setup between branches.** `t2-reference` and `11.1.x` have different migrations, so a database set up for one won't fit the other. Keep T2's version in a second clone of deploy, in a folder with a different name. Docker keeps a separate database per folder:
```bash
git clone --recurse-submodules -b t2-reference \
  https://github.com/ontrack-features-t3-2026/doubtfire-deploy.git doubtfire-deploy-t2
git -C doubtfire-deploy-t2/doubtfire-api switch t2-reference
git -C doubtfire-deploy-t2/doubtfire-web switch t2-reference
```
Only one setup can run at a time, because they use the same container names and ports. Close VS Code on one (or run `docker compose -p <folder>_devcontainer -f .devcontainer/docker-compose.yml down` from it) before opening the other. `down` keeps the database.

### 3. Check who can see what
This is where T2's code is least checked, so be thorough.
- [ ] A student can't see another student's data. Try changing ids in the URL and in API calls (http://localhost:3000/api/docs/).
- [ ] A tutor only sees their own units.
- [ ] Signed out, the endpoints refuse (401 or 419).
- [ ] For PPI: nothing shows below the minimum class size, and numbers are rounded to 10% buckets.

### 4. Decide
For each part of your area, decide one of:

| Decision | When |
|---|---|
| **Port** | It works, and doubtfire-lms has nothing like it |
| **Merge into theirs** | doubtfire-lms has the same feature; add only what T2's version does better |
| **Drop** | It's broken, unsafe, or doubtfire-lms already does it better |

Write the decision and the reason in your area's GitHub issue ([ISSUES.md](ISSUES.md)), and agree it with the lead before porting.

### 5. Port it
1. Make a branch from `11.1.x` in each repo you're changing, e.g. `feature/port-ppi` (see [CONTRIBUTING.md](CONTRIBUTING.md)).
2. Bring over T2's code. For a whole PR: `git cherry-pick -x -m 1 <merge commit>`. For part of one, copy the files you need. Fix the conflicts by hand, keeping doubtfire-lms's version of anything that isn't part of the feature. Step by step: [CHERRY-PICK.md](CHERRY-PICK.md).
3. Run the migrations, then your area's tests:
   ```bash
   cd /workspace/doubtfire-api && bundle exec rails test test/api/peer_progress_api_test.rb
   cd /workspace/doubtfire-web && npx ng test --include='src/app/dashboard/**/*.spec.ts' --watch=false
   ```
   Don't run the whole API suite: it shares the dev database and wipes your test data.
4. Repeat steps 2 and 3 of the review on `11.1.x`.
5. Open a PR into `11.1.x`, one feature per PR. In the description, link the T2 PR it comes from and say what you left out.

Large areas go in several PRs: API first, then web. Each PR should still run on its own.

### 6. Report
- Every problem you find, in T2's code or after porting, gets an issue ([ISSUES.md](ISSUES.md)). Title: `[area] what's wrong`, e.g. `[PPI] cohort size check skipped for tutors`.
- Post a short summary for your area in the team chat: what you ported, what you dropped and why, and anything you couldn't test.

## Done when

- [ ] Every part of your area has a decision: port, merge into theirs, or drop.
- [ ] Everything you're keeping is merged into `11.1.x` and works there as every role it affects.
- [ ] Every problem has an issue.
- [ ] Your summary is posted in the team chat.
