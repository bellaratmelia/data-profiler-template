# Build a data-profiler skill

**You're a researcher who has been tasked to check every survey file your project receives, and to document it so that others can use it.**

In this workshop you'll build one thing from start to finish: a **skill** that does this for you in Claude Code or Codex. You'll use Git along the way to save it, undo a mistake and share it.

| Step | What you do | Git |
|---|---|---|
| 1. Ask once | Ask the agent to check a survey file | |
| 2. Make it reusable | Turn the request into a skill | first commit |
| 3. Upgrade it | Add a data dictionary, then try a messier file | second commit |
| 4. Break it | Make a bad change, then undo it | revert |
| 5. Share it | Put it on GitHub for your team | push |

> A **skill** is like a recipe card for your agent: write the steps once, and it follows them every time.

## Before the workshop

**1. Get your own copy.** In your terminal, this makes a copy on your GitHub and downloads it to your laptop:

```bash
gh repo create my-data-profiler --template bellaratmelia/data-profiler-template --public --clone
cd my-data-profiler
```

**2. Check your setup.** Each line should answer without an error:

```bash
git --version               # Git is installed
gh auth status              # you are logged in to GitHub
git config user.name        # Git knows your name
git config user.email       # Git knows your email
```

If the last two show nothing, tell Git who you are:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

> Your name and email are stored in every commit, and this repo is public. To keep your email private, use the `noreply` address from your [GitHub email settings](https://github.com/settings/emails).

You also need Python or R; run `python --version` (`python3 --version` on a Mac) or `R --version`.

**3. Open the `my-data-profiler` folder** in Claude Code or Codex.

## During the workshop

Open [PROMPTS.md](PROMPTS.md) and follow along. The numbers to check against are on the slides.

## What's in this repo

| File | What it is |
|---|---|
| `PROMPTS.md` | Every prompt and command, in order |
| `data/wvs-synthetic.csv` | The first survey file |
| `data/wvs-synthetic-2.csv` | The second survey file; it's messier |
| `catch-up/` | Finished skills, in case you fall behind |
| `.gitignore` | The "do not ship" list: files Git will skip |

You'll create the skill folder (`.claude/skills/` or `.agents/skills/`) and `reports/` yourself. Folders that start with a dot are hidden by default; press `Cmd + Shift + .` in Finder, or turn on *View > Show > Hidden items* in Windows Explorer.

## About the data

Both files are **synthetic**. They imitate the [World Values Survey](https://www.worldvaluessurvey.org/) (Wave 7) for China, India, Kazakhstan, Singapore and Turkey, but no real person is in them, so treat any pattern as an illustration and not a finding.

Only use this repo with public or synthetic data. Never add confidential or identifiable data; the repo is public.
