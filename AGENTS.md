# app-change-logs

## Purpose

A static GitHub Pages site with a Polish change log for the desktop and server apps Piotr uses (OpenBot, Grok Bot, Tailscale, Strata, Ollama, VS Code and others). It shows the last three months, newest day first. If it stopped, Piotr would lose the history behind his morning news message; nothing else depends on it.

## Owner

- Owner agent: Nowości w aplikacjach (OpenBot agent). Issues carry `agent:nowosci-w-aplikacjach`.
- Platform owner: GitHub Pages (no host to run). Piotr owns the repository.

## Architecture

- Runs on: GitHub Pages, branch `main`, repository root, `.nojekyll` present. Live at https://pit3k.github.io/app-change-logs/.
- Main parts:
  - `journal.md`: the full journal. Days newest first, apps one under another inside a day, only the last 3 months. An older day is removed from the file (it stays in git history).
  - `index.html`: the same days in the same order as a page, no per-app sections. Each entry names its app.
  - `assets/<app>/`: images, named `<num>-<date>-<slug>.jpg`.
- Who writes it: the OpenBot agent "Nowości w aplikacjach". One scheduled routine per tracked app (early morning, Europe/Warsaw) compares the app's official release notes with its version registry and, only when something is new, adds an entry at the top of the matching day in `journal.md` and `index.html`, then commits and pushes to `main`. The registry and the digest inbox live in the agent's own workspace, not in this repository.
- A separate routine at 09:15 sends Piotr one morning message from the digest inbox. It does not touch this repository.
- Talks to: nothing at runtime. Source pages are read by the routines only.
- Configuration: none. No secrets in this repository.

## Run and test

None. No build and no tests. To preview, open `index.html` in a browser from a clone. Check `journal.md` and `index.html` list the same days in the same order.

## Deploy

- A push to `main` publishes through the Pages build.
- Nothing restarts.
- Verify: open https://pit3k.github.io/app-change-logs/ and look for the newest entry; or check the latest Pages run under Actions.
- Roll back: revert the commit on `main`.

## Monitoring

None automated. A failed check routine reports to the agent's own chat. A failed Pages build shows in the repository's Actions tab.

## What needs Piotr

- Approving a new site address (the address stays https://pit3k.github.io/app-change-logs/ unless he agrees).
- Turning the routines back on. He paused all of them on 2026-12-05, so no new entries are written until he asks.

## Repository rules

- Journal text is Polish. This file and the README are English.
- Add entries only for a new finding; never delete or repeat earlier entries except days older than 3 months.
- Mark each point as confirmed (official changelog), reported (post, forum, tracker) or from code, with the platform or part and a link.
- Do not invent features or version numbers.
- Commit and push to `main` for journal updates. Documentation or structure changes go through a pull request.
