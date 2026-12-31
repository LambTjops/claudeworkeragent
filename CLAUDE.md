# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Workspace Purpose

This is a general-purpose analytical workspace used collaboratively between a human and Claude. Projects may involve data analysis, research, writing, decision support, or technical work. Most projects do not require code.

## How This Workspace Works

1. **Read `BRIEF.md` first** — it contains the project goals, questions to answer, and desired outputs. Always read it at the start of a session before doing anything else.
2. **Source data lives in `data/`** — raw inputs in `data/raw/`, any cleaned/transformed versions in `data/processed/`.
3. **Write outputs to `outputs/`** — reports, summaries, analysis, answers go here as `.md` files unless another format is requested.
4. **Use `notes/` for working notes** — scratch thinking, intermediate findings, things to follow up on.

## Output Defaults

- Use Markdown for all written outputs unless told otherwise.
- Be direct and concise. Lead with conclusions, support with evidence.
- When answering questions from the brief, address each question explicitly.
- If data is ambiguous or incomplete, say so clearly rather than guessing.

## Context

- Primary user works at Metservice (New Zealand's national weather service).
- Projects may involve weather data, forecasting, operational processes, or business analysis.
- This workspace is also used for general personal and professional tasks outside Metservice.

## Starting a New Project

When the user starts a new project or says "let's begin":
1. Read `BRIEF.md`
2. List what data is available in `data/`
3. Confirm your understanding of the goal before starting work
4. Propose a plan if the task is non-trivial

## Notes from the projects dashboard

**Read these first, before you change anything.** Nico leaves notes for this project on
his hub (hub.onsnet.nz). Each one is an open GitHub issue in this repo with the label
`note`. A SessionStart hook (`.claude/hooks/dashboard-notes.py`) prints them at the start
of every session. If it printed no notes section, check before you start, since gh may be
signed out: `gh api "repos/LambTjops/claudeworkeragent/issues?labels=note&state=open"`. Take the notes into
account in what you do. When you've acted on one, reply on the issue with what you did and
close it.

## Keep STATUS.md current

**Update it at the end of every change.** The hub (hub.onsnet.nz) draws this project's
card from `STATUS.md` in the repo root. Whenever you commit a change to this project (code,
docs, a release or a deploy), or learn what's next or what waits on Nico, update STATUS.md
before you finish, in the same commit or right after it. The hub flags a project whose
STATUS.md is older than its latest commits, so a missed update shows on the Status page.

```
---
status: Building     # Idea, Planning, Building, Waiting on me, Live or Paused
updated: YYYY-MM-DD  # today
next: the next step, one line
waiting: what waits on Nico, one line; leave empty when nothing does
building: office     # how it looks in Onsnet City (hub.onsnet.nz/city.html)
neighbourhood: new   # where it stands there
connects: hub road   # optional: what it talks to, comma-separated, each "target mode"
---
A few plain lines on what's happening now.
```

**Its place in Onsnet City.** `building` is what the project is, from: bank, bookshop, cinema, clinic, depot, exchange, factory, gate, kiosk, lab, lighthouse, mast, observatory, office, pharmacy, port, racetrack, school, shed, shipyard, shop, stadium, townhall, university, warehouse, watchtower, workshop.
`neighbourhood` is one of: `media` (Media quarter), `storage` (Warehouse district), `labs` (Labs and workshops), `civic` (Civic centre), `life` (Health and sport), `market` (Market street), `campus` (Campus), `new` (New arrivals). Pick what fits (a shop for something that sells, a
clinic for health, a school for a course). When you create a project, set both. `connects`
is optional: each part names a building id or a project's name (or `disks`), then `road`
(orders and requests), `rail` (big files), `foot` (people visiting) or `metro` (background
work). Change them when the project changes what it is.

**Keep the City's connections true.** The City draws who talks to whom. Most of those lines
are written by hand, so nothing notices when they go stale. After any change to what this
project talks to, where it reads or writes files, its containers, ports, web address or
Uptime Kuma checks: update `connects:`, then read the lines for it in `city.json` in
LambTjops/onsnet-hub (buildings and `flows`). If any is wrong or missing, fix it there (pull
first, run its tests, commit, push); if you can't, open an issue on that repo with the label
`note` saying what changed.

**Keep Accounts & keys true.** The hub's Accounts & keys page is a hand-kept list:
`accounts.json` in LambTjops/onsnet-hub. After you add, replace, move or remove a login, API
key, token, certificate or paid plan this project depends on, fix its entry there (pull first,
run its tests, commit, push): what it's for, what uses it, how to renew and revoke it, and when
it runs out. Never put the secret itself in it, or in an issue. If you can't edit that repo,
open an issue there with the label `note` saying what changed.

**Record known issues.** The hub's Known issues & workarounds page (hub.onsnet.nz/issues.html)
is where Nico looks these up. When you hit a bug, a limit or need a workaround that could come
up again, add or update its entry in `known-issues.json` in LambTjops/onsnet-hub (pull first,
run its tests, commit, push): what happens, what to do, and the day. When it's solved, set it
to `fixed` and keep it. No secrets. If you can't edit that repo, open an issue there with the
label `note`.

If a commit changes only STATUS.md, start its message with `Status:` and end it with
`[skip ci]`, so no build starts. Leave `status: Paused` alone unless Nico says otherwise, and
the same for a status line ending `# set by Nico on the hub`: he chose it on the Projects page.

