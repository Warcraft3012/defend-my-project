# Defend my project

A [Claude Code](https://claude.com/claude-code) skill that interviews you about your own code and checks your answers against it.

If you built a project with AI, you may not be able to explain all of it. This finds the parts you can't explain before an interviewer does. It asks first and explains after, because reading a good summary only feels like understanding.

## What happens

1. Claude reads your project and shows a short brief.
2. It asks six questions, one at a time: the pitch, the main flow, a design decision, the evidence that it works, a failure, and the limits.
3. After each answer it says what was right and what you missed, with the file and line.
4. At the end you get what to study first and the weak spots it found in the code.

A question looks like this:

> Your search runs both a keyword search and a meaning search, then merges them. Why both, and what would you lose by dropping one?

And this is it catching a wrong answer, shortened from a test on a small link shortener:

> **Answer:** The link is sent to the server, it picks a random code, saves it in a SQLite database, and sends the code back.
>
> **Verdict:** wrong.
>
> - **Not random.** The same link always gives the same code: the first 4 characters of its SHA-256 hash (`app.py:10`).
> - **Not SQLite.** There is no database. It writes a dictionary to `links.json` (`app.py:12`).

## Install

You need [Claude Code](https://claude.com/claude-code) and [Git](https://git-scm.com).

**Windows (PowerShell)**

```powershell
git clone https://github.com/Warcraft3012/defend-my-project.git "$HOME\.claude\skills\defend-my-project"
```

**Mac or Linux**

```bash
git clone https://github.com/Warcraft3012/defend-my-project.git ~/.claude/skills/defend-my-project
```

Then start a new Claude Code session.

Without Git: download [SKILL.md](SKILL.md) and save it as `.claude/skills/defend-my-project/SKILL.md` in your home folder.

## Use

Open Claude Code in your project's folder and type:

```
/defend-my-project
```

To focus on one part, name it: `/defend-my-project the login flow`. Say "stop" at any time to get your results early.

## Update or remove

To update, run this in the `defend-my-project` folder you installed:

```
git pull
```

To remove it, delete that folder.

## Good to know

- The skill tells Claude not to change your files, and not to open `.env` files or keys.
- Claude reads your code to do this, so it uses your Claude plan like any other session.
- Claude can be wrong. If you disagree with a verdict, open the file and line it cites.
- Code shows what was built, rarely why. The skill asks you for the reasons instead of making them up.

## Feedback

Tried it? [Open an issue](https://github.com/Warcraft3012/defend-my-project/issues/new) and say what confused you or what it judged wrongly. If it helped, a star helps others find it.

## Licence

[MIT](LICENSE)
