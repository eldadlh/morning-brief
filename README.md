# Morning Brief

A free morning brief for your phone, built by Claude. Each morning you get 1 private page with today's plan, your top 3 and what else needs you, taken from your own email and calendar.

**It never changes your files.** It works with any folder you use with Claude, however you organise it.

## Set it up

1. Open the Claude app on your computer, go to the **Code** tab and choose the folder you already use. Any folder is fine.
2. Start a new chat and paste this:

   ```text
   Look at this repo: https://github.com/eldadlh/morning-brief
   Read its instructions and set up this morning brief for me.
   ```

3. Claude may ask for permission to install it. Read what it says and say yes if you are happy.
4. Answer its 7 short questions.

**You need:** the Claude desktop app and an email or calendar from Google or Microsoft. A paid Claude plan is needed for the brief to arrive by itself. Without one, type "good morning" when you want it.

**If Claude cannot install it,** type this in the chat box yourself, then start a new chat and say "set up my morning brief":

```text
/plugin install morning-brief --marketplace eldadlh/morning-brief
```

## What it adds

| What | Where |
|---|---|
| The plugin | Claude's own area on your computer (`~/.claude/plugins`), with an entry in Claude's settings to turn it on |
| Your choices | A new `Morning Brief` folder in your Documents. If you already have one, yours is left alone and the new one is called `Morning Brief (Claude)` |
| Your brief | A private page in your Claude account |
| The daily run | A scheduled task in your Claude account, only if you say yes |

It adds nothing to the folder you work in. `CLAUDE.md`, memory, skills and any older morning brief stay as they are.

It reads your email and calendar. It never sends, replies, deletes or pays.

## Update it

Paste this in a new chat:

```text
Look at this repo: https://github.com/eldadlh/morning-brief
Update my morning brief to the newest version and keep my choices.
```

## Remove it

1. Turn off the task called "Morning brief" at https://claude.ai/code/routines, if you scheduled it.
2. Ask Claude: "Uninstall the morning-brief plugin."
3. Delete the `Morning Brief` folder in your Documents if you no longer want your choices.

## Instructions for Claude

**The first rule:** never change, move, rename, replace or delete anything the person already has. Do not copy files from this repository into the folder they have open.

**To install:**

1. Tell them in 1 line what you will add and where, from the table above.
2. Run these 2 commands:

   ```bash
   claude plugin marketplace add eldadlh/morning-brief
   claude plugin install morning-brief@morning-brief --scope user
   ```

   If `claude` is not found, use the full path in the `CLAUDE_CODE_EXECPATH` environment variable in its place. If the commands still fail, do not copy the files by hand. Give them the `/plugin install` line above to type.
3. Run `claude plugin list --json`, find `morning-brief@morning-brief` and take its `installPath`. Read `skills/setup/SKILL.md` there in full and follow it from STEP 0. They do not need a new chat for this.
4. When setup ends, tell them that "good morning" starts the brief in any new chat.

**To update:**

1. Run `claude plugin marketplace update morning-brief`, then `claude plugin update morning-brief@morning-brief`.
2. If their `my-brief.md` has a schedule link, put the new text of `skills/brief/SKILL.md` in that 1 task under THE METHOD, because the task carries its own copy. Change nothing else in it and no other task.
3. Do not run the setup questions again.

**To uninstall:** run `claude plugin uninstall morning-brief@morning-brief`, then `claude plugin marketplace remove morning-brief`. Remind them about steps 1 and 3 under "Remove it". Never delete their folder yourself.

## Licence

MIT: free to use, change and share.
