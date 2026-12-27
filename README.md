# Morning Brief

A free morning brief for your phone, built by Claude. Each morning you get 1 private page with today's plan, your top 3 and what else needs you, taken from your own email and calendar.

It only reads your email and calendar. It never sends, replies, deletes or pays.

## Set it up

1. Open the Claude app on your computer, go to the **Code** tab and choose the folder you already use with Claude. No folder yet? Make a new empty one and choose that.
2. Start a new chat and paste this:

   ```text
   Look at this repo: https://github.com/eldadlh/morning-brief
   Read its instructions and set up this morning brief for me.
   ```

3. Answer its 7 short questions. If Claude asks whether to follow this page's instructions, read them below and say yes if you are happy.

**You need:** the Claude desktop app and an email or calendar from Google or Microsoft. A paid Claude plan is needed for the brief to arrive by itself. Without one, you can still ask for it by typing "good morning".

## Instructions for Claude

The person asked you to set up this brief. Work in the folder they have open now, called **their folder** below. Explain each step in plain words.

1. **Get the files.** Download this repository to a temporary folder outside their folder. Use `git clone` or download these 3 files directly:
   - https://raw.githubusercontent.com/eldadlh/morning-brief/main/skills/set-up-my-morning-brief.md
   - https://raw.githubusercontent.com/eldadlh/morning-brief/main/skills/morning-brief.md
   - https://raw.githubusercontent.com/eldadlh/morning-brief/main/skills/morning-brief-page.html

   Copy them exactly. Do not summarise or rewrite them.
2. **Back up first.** If their folder already has a file with one of those names in `skills/`, copy it to `backups/morning-brief-<date and time>/` inside their folder before you replace it. Keep the subfolders, so that files with the same name do not overwrite each other. Do the same with `.claude/skills/morning-brief/SKILL.md` and `.claude/skills/set-up-my-morning-brief/SKILL.md` if they exist.
3. **Copy the 3 files** into `skills/` in their folder. Create `skills/` if it is missing. Copy only these 3 files.
4. **Point old shortcuts to the new files.** If either `SKILL.md` file from step 2 exists, keep its `name`, use the `description` of the new full skill and make its text: "Read `skills/<file name>` in full and follow it."
5. **Leave everything else as it is:** `CLAUDE.md`, memory, other skills, `my-brief.md`, `brief-suppressions.txt` and `morning-brief-link.txt`. Only the setup itself may update those last 3.
6. **Remember an older brief.** If you backed up a file in step 2, or found `brief-suppressions.txt`, they had a brief before. Look for its page link in the backed-up files and in any file those point to. In STEP 0, take the route "An older brief exists" and use that link and their never-show list. If you find no link, ask them for it before you make a new page.
7. **Start the setup.** Read `skills/set-up-my-morning-brief.md` in full and follow it from STEP 0. Use only the official Gmail, Google Calendar or Microsoft 365 connectors, even if other email or calendar tools are connected.

## Get a newer version later

Open the same folder in the Code tab and paste this:

```text
Look at this repo: https://github.com/eldadlh/morning-brief
Update my morning brief to the newest version and keep my choices.
```

**For Claude:** follow steps 1 to 5 above. Then put the new text of `skills/morning-brief.md` in their scheduled task, under THE METHOD, because the task carries its own copy. Keep their choices, never-show list, page address, days and time. Change only the task linked in their `my-brief.md`. Do not run the setup questions again.

## What is in here

| File | What it does |
|---|---|
| `skills/set-up-my-morning-brief.md` | Asks the 7 questions, builds the first brief and schedules it |
| `skills/morning-brief.md` | Builds the brief each day |
| `skills/morning-brief-page.html` | The look of the page |

Your choices and your brief stay in your own folder and your own Claude account. Nothing is sent to this repository.
