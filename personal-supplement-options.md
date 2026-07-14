# Supplementing a shared `AGENTS.md` with personal instructions (pi)

Problem: the team shares a committed `AGENTS.md`. You want to add personal
preferences / opinions / expected-behavior instructions **without modifying
the shared file**.

Key fact: **pi concatenates all matching context files** at startup. It loads
`AGENTS.md` *and* `CLAUDE.md` from `~/.pi/agent/`, every parent directory
walking up from the cwd, and the current directory. Your personal file layers
on top of the team file automatically — no edit to `AGENTS.md` required.

---

## Option 1 — Global personal file (cross-project preferences)

```
~/.pi/agent/AGENTS.md
```

- Loaded for **every** project, concatenated with each repo's `AGENTS.md`.
- Best for durable personal style/preferences that apply everywhere.
- Lives in your home dir; never touches any team repo.

## Option 2 — Per-project personal file, kept out of git (this repo only)

pi loads **both** `AGENTS.md` and `CLAUDE.md` from the same directory and
concatenates them. Drop a personal `CLAUDE.md` beside the team `AGENTS.md`,
then exclude it **locally** so teammates never see it:

```bash
echo "CLAUDE.md" >> .git/info/exclude   # local-only ignore (not the shared .gitignore)
```

- Team `AGENTS.md` stays untouched.
- Your `CLAUDE.md` is invisible to the repo / other contributors.
- Scoped to just this project.

## Option 3 — Append to the system prompt

```
~/.pi/agent/APPEND_SYSTEM.md   (global)
.pi/APPEND_SYSTEM.md            (project — also excludable via .git/info/exclude)
```

- Appends to the system prompt rather than the context-file section.
- Higher-priority framing; good for hard rules ("you may not X until Y").
- Project variant can be kept out of git the same way as Option 2.

---

## Pointing at opinion files instead of inlining

Any option above can be a short index that forces the agent to read separate
files, rather than pasting their contents:

```markdown
# My personal supplement — read before acting
Read these in full before your first action:
- ./coordinator-delegation-pattern.md
- ~/my-standards/code-of-conduct.md
```

To make reading unavoidable (not just requested): prohibit the alternative
("you may not edit until you have read and quoted one line from each doc"),
require proof (open with a 3-line summary), or gate on a token found in the
doc. Soft "please read X" instructions get skipped.

## Notes

- Disable all context-file loading with `--no-context-files` / `-nc`.
- pi walks parent directories from cwd, so a personal file in a parent dir
  above the repo is also picked up.
- Loaded context files are listed in the startup header — verify yours
  appears there.
