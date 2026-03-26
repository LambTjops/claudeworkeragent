# Getting Started

This repo is a **template** for analytical projects using Claude Code. Each new project gets its own copy — one repo per project.

## Starting a New Project

### 1. Create a new repo from this template

1. Go to this repo on GitHub
2. Click **"Use this template" → "Create a new repository"**
3. Name it for your project (e.g. `my-project-name`)
4. Set visibility (public or private)
5. Click **"Create repository"**

### 2. Clone it locally (in WSL)

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git ~/<your-repo-name>
cd ~/<your-repo-name>
```

### 3. Open in VS Code

```bash
code .
```

### 4. Edit BRIEF.md

Describe your project goals, questions to answer, and expected outputs. Claude reads this first at the start of every session.

---

## Folder Structure

```
your-project/
├── BRIEF.md          ← project goals and questions (edit this first)
├── CLAUDE.md         ← instructions for Claude (leave as-is)
├── GETTING_STARTED.md
├── data/
│   ├── raw/          ← drop source data here, don't modify
│   └── processed/    ← cleaned/transformed data goes here
├── notes/            ← working notes and intermediate findings
└── outputs/          ← final reports, summaries, answers
```

---

## Working with Claude Code

Start a session by running `claude` in your project directory. Claude will read `BRIEF.md` automatically and confirm its understanding before starting work.

### Useful commands

| Command | What it does |
|---|---|
| `claude` | Start a Claude Code session |
| `git status` | See what files have changed |
| `git add . && git commit -m "message"` | Save your work |
| `git push` | Push changes to GitHub |

---

## GitHub Authentication (first time only)

```bash
gh auth login
```

Follow the prompts — choose **GitHub.com** and **HTTPS**, then authenticate in the browser.
