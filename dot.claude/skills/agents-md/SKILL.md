---
name: agents-md
description: Write, extend or clean up the AGENTS.md or CLAUDE.md of a repo. Use when the user asks to create, review or shorten such a file, or before you add more than a line to one.
---

# AGENTS.md for a repo

The file is in the context of every session, so each line must change what an
agent does. The test for a line: would an agent get this wrong without it?
If not, leave it out.

## Write

1. Read the build files, the scripts and the existing docs first, and any
   `AGENTS.md` or `CLAUDE.md` already there. Keep what is still true in them.
2. Collect what the code does not show at a glance:
   - traps: a command or an edit that looks right and does not work;
   - places that must change together;
   - what not to run or delete, and why;
   - which files are generated, and from what;
   - how to check a change, with the exact command.
3. Verify each claim: run it, or read the code that proves it. Use a dry run
   or a copy in a temporary directory when the command changes something.
   Drop a claim you cannot verify, or tell the user about it.
4. Put the text in `AGENTS.md`. Make `CLAUDE.md` the single line `@AGENTS.md`,
   so that every tool reads the same rules. If `CLAUDE.md` already has text of
   its own, ask before you move it.

## Leave out

- Directory listings, a retold README, a list of dependencies.
- General advice such as "write clean code" or "add tests".
- Rules that are already in the user's global instructions.
- Facts about one machine, current tasks, history, dates.
- In a public repo: private paths, internal names, hosts, anything secret.

## Style

- Turn a verified fact into an action. "`config.mk` uses `override`" leaves
  the conclusion to the reader. Write "To change `CFG_X`, edit `config.mk`:
  `make CFG_X=...` has no effect, because the file uses `override`."
- One statement, one fact, in one place, so that it can be checked and
  removed alone. Use one term for one thing.
- Be exact: the command, the path, the condition. No "usually", "be careful"
  or "may cause problems".
- "Must" and "do not" are hard rules; "prefer" leaves the choice to the
  agent. Do not mix them.
- Give the reason in a few words when it is not obvious: it lets the agent
  handle a case that the rule does not name.
- Short sections with bullets, grouped by task. Aim for under 70 lines. When
  the file grows, cut the weakest lines first; move rules for one subsystem
  to an `AGENTS.md` in its directory.

## Extend or clean up

- Check the old lines against the code and remove the false ones.
- Prefer to change an existing line over adding one.

## Finish

Report the bugs you found on the way as a separate list and do not fix them.
Leave the files uncommitted for review.
