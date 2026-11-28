# Reviewing T2's features

`t3-keystone` already contains all of T2 2026's work. T2 merged it into their own branch, sometimes with only a quick review (some very large PRs had none). Thoth Tech hasn't reviewed it yet either.

So before we build on it, **each of us owns one feature area and checks it actually works.** This is different from [REVIEWING.md](REVIEWING.md): you're not approving a diff, you're testing a feature that's already merged and reporting what's broken.

## The areas

Each area lists the T2 PRs on Thoth Tech that hold its code, so you can read the description and the diff there.

| # | Area | API PRs | Web PRs | Where to look |
|---|---|---|---|---|
| 1 | **Peer progress (PPI) and cross-unit dashboard** | [#126](https://github.com/thoth-tech/doubtfire-api/pull/126) | [#542](https://github.com/thoth-tech/doubtfire-web/pull/542) | api `app/api/peer_progress_api.rb`, `app/services/peer_progress_*`; web `src/app/dashboard/f-cross-dashboard*` |
| 2 | **Notifications** (in-app, email, push, extra emails, staff attention) | [#122](https://github.com/thoth-tech/doubtfire-api/pull/122) | [#538](https://github.com/thoth-tech/doubtfire-web/pull/538) | api `notifications_api.rb`, `attention_api.rb`, `push_subscriptions_api.rb`; web `src/app/common/notification*` |
| 3 | **Submissions and feedback** (processing, DOCX feedback, upload rules, celebrations) | [#123](https://github.com/thoth-tech/doubtfire-api/pull/123) | [#539](https://github.com/thoth-tech/doubtfire-web/pull/539), [#547](https://github.com/thoth-tech/doubtfire-web/pull/547) | api `app/api/submission/`, `file_helper.rb`; web `src/app/common/file-*` |
| 4 | **Unit Hub and calendar** (announcements, sessions, Teams sync, iCal) | [#124](https://github.com/thoth-tech/doubtfire-api/pull/124), [#125](https://github.com/thoth-tech/doubtfire-api/pull/125) | [#540](https://github.com/thoth-tech/doubtfire-web/pull/540), [#541](https://github.com/thoth-tech/doubtfire-web/pull/541) | api `unit_hub_api.rb`, `webcal*_api.rb`; web `src/app/unit-hub/` |
| 5 | **Theme, page redesign and dark mode** | | [#536](https://github.com/thoth-tech/doubtfire-web/pull/536), [#545](https://github.com/thoth-tech/doubtfire-web/pull/545), [#546](https://github.com/thoth-tech/doubtfire-web/pull/546) | every page, in light and dark |
| 6 | **Security, permissions and accessibility** | [#120](https://github.com/thoth-tech/doubtfire-api/pull/120), [#121](https://github.com/thoth-tech/doubtfire-api/pull/121) | [#535](https://github.com/thoth-tech/doubtfire-web/pull/535), [#543](https://github.com/thoth-tech/doubtfire-web/pull/543) | api `authentication_*`, `settings_public_api.rb`; web: keyboard and screen reader use |
| 7 | **Platform, shared UI and demo mode** | [#119](https://github.com/thoth-tech/doubtfire-api/pull/119), [#127](https://github.com/thoth-tech/doubtfire-api/pull/127) | [#534](https://github.com/thoth-tech/doubtfire-web/pull/534), [#537](https://github.com/thoth-tech/doubtfire-web/pull/537), [#544](https://github.com/thoth-tech/doubtfire-web/pull/544) | CI workflows, deploy [#43](https://github.com/thoth-tech/doubtfire-deploy/pull/43), `src/app/demo/` |

Areas 5 and 7 are the biggest (web #537 and #545 are over 25,000 lines each). Skim the diff, but spend your time using the app.

## How to review your area

Work on `t3-keystone` in all three repos, with the app running (see [SETUP.md](SETUP.md)).

### 1. Learn it (about an hour)
- [ ] Read the PR descriptions linked above.
- [ ] Find the main files and skim them: endpoints, models, components.
- [ ] Write down, in a sentence each, what the feature is meant to do for a student, a tutor and a convenor.

### 2. Use it
Sign in as each role it affects (password `password`): `student_1`, `atutor`, `aconvenor`, `aadmin`.
- [ ] The main path works from start to finish.
- [ ] Empty states: no tasks, no data, a brand new unit.
- [ ] Errors: bad input, a huge file, refreshing mid-way, the API stopped.
- [ ] Light and dark mode both look right.
- [ ] Usable with the keyboard only, and at phone width.

### 3. Check who can see what
This is where T2's code is least checked, so be thorough.
- [ ] A student can't see another student's data. Try changing ids in the URL and in API calls (http://localhost:3000/api/docs/).
- [ ] A tutor only sees their own units.
- [ ] Signed out, the endpoints refuse (401 or 419).
- [ ] For PPI: nothing shows below the minimum class size, and numbers are rounded to 10% buckets.

### 4. Run the tests
In the dev container, run only your area's test files, e.g.:
```bash
cd /workspace/doubtfire-api && bundle exec rails test test/api/peer_progress_api_test.rb
cd /workspace/doubtfire-web && npx ng test --include='src/app/dashboard/**/*.spec.ts' --watch=false
```
Don't run the whole API suite: it shares the dev database and wipes your test data.

### 5. Report
For **each** problem you find, [open a GitHub issue](ISSUES.md) (the bug form asks for all of this):
- **Title:** `[area] what's wrong`, e.g. `[PPI] cohort size check skipped for tutors`
- **Body:** steps to reproduce, what you expected, what happened, the role you used, and a screenshot if it's visual.
- **Label:** `bug`, `security`, `a11y` or `tidy-up`, plus how bad it is: *blocks use*, *wrong but usable*, or *cosmetic*.

Then post a short summary for your area in the team chat: what works, what doesn't, and anything you couldn't test.

## Fixing what you find

Fixes are normal PRs: a `fix/<short-name>` branch from `t3-keystone`, one problem per PR, following [CONTRIBUTING.md](CONTRIBUTING.md). Put `Fixes ontrack-features-t3-2026/team-guide#<issue>` in the PR description.

If a whole area turns out to be badly broken, tell the lead. Each T2 PR is a single merge commit on `t3-keystone`, so a whole PR can be taken out cleanly if we need to.

## Done when

- [ ] Every part of your area has been used as every role it affects.
- [ ] Every problem has an issue.
- [ ] Your summary is posted in the team chat.
