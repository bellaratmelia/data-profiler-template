# Prompts and commands

Everything to copy and paste during the workshop, in order.

- **Prompts** go into Claude Code or Codex.
- **Commands** go into your terminal, inside this folder. You type these yourself.

Your results will be worded differently from your neighbour's. The numbers should be the same.

---

## Step 1: Ask once

**Prompt**

```text
Look at data/wvs-synthetic.csv. Tell me the number of rows and columns, the type of each column, the empty cells per column and in total, and any duplicate rows. Don't change any files.
```

**Check:** compare the numbers with the ones on the slide before you trust them.

---

## Step 2: Make it reusable

**Prompt**

```text
I'll need to do this for every new survey file. Turn it into a skill called data-profiler, saved inside this project. It should run a script, so the numbers come out the same every time, and save the report as a web page: reports/<file name>-report.html. Use only what is already installed on this laptop. Don't commit anything, I'll do that myself.
```

**Try it:** start a new session in this same folder, then ask:

```text
Profile data/wvs-synthetic.csv
```

**Check:** did it use the data-profiler skill, and are the numbers the same as in Step 1? Open the report in the `reports` folder.

If the skill isn't picked up:

| Tool | Reload | Call it by name |
|---|---|---|
| Claude Code | `/reload-skills` | `/data-profiler` |
| Codex | restart Codex | `$data-profiler` |

**Commands: your first save point**

```bash
git add .                                    # choose what goes in the save point
git commit -m "First working data-profiler"  # save it with a label
```

---

## Step 3: Upgrade it

**Prompt 1: add the data dictionary**

```text
Upgrade the data-profiler skill. Keep the current report, and also save a data dictionary as a Markdown file: reports/<file name>-dictionary.md. For each column, give the name, the data type, and the minimum and maximum if it is numeric, or the list of values if it is categorical. Treat ID columns as identifiers, with no range. Then run it on data/wvs-synthetic.csv.
```

**Prompt 2: try the second file**

```text
Run the data-profiler on data/wvs-synthetic-2.csv
```

**Check:** open the new dictionary and look at `life_satisfaction`, which is a scale from 1 to 10. What is wrong?

**Prompt 3: teach it about missing codes**

```text
In this survey, -1 (don't know) and -2 (no answer) mean the answer is missing. Update the skill to count these as missing, separately from empty cells. Leave them out of the ranges and the lists of values, and show the codes in the dictionary. Then re-run it on both files.
```

**Check:** the scales in the second file should now read 1 to 10, and the first file should still have the same number of empty cells as in Step 1.

**Commands: your second save point**

```bash
git add .
git commit -m "Add data dictionary and missing codes"
```

---

## Step 4: Break it, then undo it

**Prompt**

```text
Change the skill so the data dictionary is shorter and punchier. Remove anything boring, then re-run it on both files.
```

**Commands: save it, then see what changed**

```bash
git add .
git commit -m "Make the dictionary punchier"
git diff HEAD~1 -- reports/wvs-synthetic-2-dictionary.md   # - is removed, + is added; press q to leave
```

**Check:** could a teammate still use this dictionary? Are the ranges and lists of values still there?

**Commands: undo it**

```bash
git log --oneline            # list your save points
git revert --no-edit HEAD    # undo the last one, and keep the history
```

Open the dictionary again; the details are back.

---

## Step 5: Share it

**Command**

```bash
git push    # send all your save points to GitHub
```

**Check:** run `gh repo view --web` to open your repo in the browser. Find your skill folder, then open the data dictionary in `reports`; GitHub shows it as a formatted page.

---

## Fell behind?

`catch-up/` has a finished skill for the end of Step 2 and Step 3. It needs Python. Change the file name to the step you need:

```text
Unzip catch-up/after-step-2.zip and put the data-profiler folder inside this project's skills folder: .claude/skills/ if you are Claude Code, or .agents/skills/ if you are Codex. Replace any data-profiler skill that is already there. Then run it on data/wvs-synthetic.csv. Don't commit anything.
```
