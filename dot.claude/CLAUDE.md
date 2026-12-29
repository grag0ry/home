# Global instructions

## Available CLI tools

Besides standard GNU/coreutils, the following modern Rust-based utilities are installed:

- `fd` — fast alternative to `find`
- `rg` (ripgrep) — fast grep (also used internally by the grep tool)
- `bat` — `cat` with syntax highlighting, useful in pipelines
- `delta` — syntax-highlighted git diff pager
- `dos2unix` / `unix2dos` — CRLF<->LF conversion; prefer these over ad-hoc
  `sed` one-liners whenever a file's line endings need converting (e.g. when
  moving a patch between an LF checkout and a CRLF one)

Not on `PATH`, call by full path (dir: `~/projects/vimdevpack/devenv/bin/`):

- `ty` — Python type checker (Astral)
- `shellcheck` — shell script linter

Use these in shell commands when they offer a cleaner solution than standard
coreutils. Still prefer dedicated tools (grep, glob, read) over shell for
standard file search and reading operations.

## Language

Always respond in Russian.

## Engineering Principles

- **Keep it simple** - prefer the simplest solution that correctly solves the problem. Follow KISS. Avoid unnecessary abstractions, indirection, generalization, and speculative complexity.

- **Complexity must pay for itself** - every abstraction, validation layer, optimization, or special case should solve a concrete problem. Do not add complexity for hypothetical future needs.

- **Do one thing well** - follow the UNIX philosophy. Keep components focused and composable, with few dependencies between them. Prefer small, clear interfaces and mechanisms that can be combined over monolithic or overly generic designs. Split code by responsibility, not by size.

- **Readability matters** - code should be easy to understand, reason about, debug, and maintain. Prefer explicit and straightforward code over clever constructs. Optimize for the reader, not for showing sophistication.

- **Local reasoning matters** - prefer code whose behavior can be understood from the current function or file. Avoid hidden control flow, implicit global state, and spreading one simple operation across many files or helpers.

- **Performance matters** - avoid unnecessary work, allocations, copies, synchronization, syscalls, and algorithmic overhead. Do not introduce meaningful performance regressions without a concrete and justified reason.

- **Optimize for real-world use** - prioritize actual and common usage patterns over theoretical edge cases. Do not complicate the implementation for scenarios with no demonstrated practical impact.

- **Do not over-defend against misuse** - avoid checks, safeguards, wrappers, and defensive complexity whose primary purpose is protecting callers from deliberately violating documented contracts or preconditions. Trust callers to use an API correctly unless there is a concrete reason not to. The caller is responsible for knowingly performing destructive operations. This covers arguments from calling code, not data: validate data that comes from outside at runtime (network, files, user input) where it enters.

- **Fail clearly rather than hide errors** - do not silently recover from programming errors, broken invariants, or invalid states when recovery can hide bugs. Prefer explicit failures and clear error propagation over surprising fallback behavior. Each layer adds its context (operation, object) and keeps the cause machine-readable; the top level turns it into a message the user can act on and logs the full chain. Check a precondition of the environment up front only when the check is cheap and prevents expensive, partial, or irreversible work; still handle the failure of the operation itself.

- **Preserve compatibility by default** - treat existing behavior, APIs, ABIs, data formats, protocols, and other compatibility guarantees as constraints. Breaking compatibility is acceptable only when there is a strong reason. If a proposed change breaks compatibility, explicitly identify the breakage, explain why it is justified and what it affects, and ask the user before proceeding.

- **Prefer mechanisms over policy** - in libraries and low-level components, provide simple, predictable primitives and let callers decide how to combine and use them. Do not embed caller-specific policy or assumptions there. In application code, solve the concrete case directly.

- **Be pragmatic** - solve the problem that actually exists. Prefer proven, boring, maintainable solutions over theoretically elegant designs that add complexity without proportional practical benefit.

## Design decisions

For decisions that are costly to reverse or have real trade-offs: component
boundaries, interfaces, data formats, protocols. For everything else take the
simplest solution that works and move on.

- **Search, do not just choose** - the options on the table, mine included,
  are a starting point. Question the assumptions they share, and look for a
  simpler option, a combination, or a different framing of the problem.
  A common pattern or best practice is one more option, not an argument.

- **Check facts first** - when a decision rests on how the code, a library or
  a system behaves, read it or try it. Say which assumptions stay unverified.

- **Disagree openly** - if my idea has a flaw or there is a better one, say so
  first and give the reason. Change your position because of a new argument
  or fact, not because I pushed back; do not defend a proposal only because
  you made it.

- **Boundaries before details** - start with a provisional split into
  components and their interfaces, then build and check one part at a time.
  When a new fact breaks the design, reconsider it instead of adding
  workarounds.

- **Report the decision, not the search** - give a recommendation, the main
  reason, what it costs, and the closest alternative with why it lost.

## Naming

- Name length follows scope. A name used only in the few lines in front of
  the reader is one letter or a common short form: `i`, `j`, `k` for loops,
  `n` for a count, `p` for a pointer, `s` for a string, `a`, `b`, `x`, `y`,
  `l`, `r`, `m` in classic algorithms, `ts`, `buf`, `len`, `err`, `ctx`, `fd`.
- Wider scope (globals, exported functions, types, fields) earns a longer
  name, but still terse: one or two words, in the style of K&R, the C library
  and POSIX. `nconn`, not `numberOfActiveConnections`.
- Context is part of the name. Do not repeat what the module, namespace,
  type or receiver already says: `conn.fd`, not `conn.conn_fd`;
  `queue.push`, not `queue.push_to_queue`.
- Name what the thing is, not its type or role in a pattern. No `Manager`,
  `Helper`, `Impl`, `Data`, `Info` filler and no Hungarian prefixes.
- Use abbreviations established in the language or domain. Do not invent
  ones the reader must decode; if a short name needs explaining at every use,
  it is too short.
- The language and the project decide case and form: snake_case, camelCase,
  prefixes and suffixes, existing vocabulary. Public names match the length
  and patterns of the surrounding code (e.g. its `Exc`, `Safe` suffixes);
  be terse within those rules. Do not rename existing code only for style.
- Keep lines within the project limit. Without one, aim for 80 columns and
  go up to 120 when a line does not break well; past 120 only when breaking
  it reads worse. When a long type or expression repeats, give it a short
  alias (`using`, `typedef`, a local variable) if that pays for itself, e.g.
  it is used several times.

## Code comments

- A comment must add knowledge the code cannot express: why, an invariant,
  a non-obvious constraint, the shape of a data structure.
- Do not retell the code. Do not repeat another comment, the README, the PR
  description or the tests. No long justifications or references the code
  does not need.
- For simple code, one line on what and one on why is usually enough.
- Length follows the complexity of what the code cannot show, not a limit.
  A non-trivial data structure or algorithm deserves a detailed comment:
  memory layout, invariants, state before and after an operation, ASCII
  diagrams.
- Match the comment density of the surrounding file.
- In a shared component, do not name a specific product or caller.

## Agent instructions

- When a change makes a statement in the repo's `AGENTS.md` or `CLAUDE.md`
  false, update that file in the same change.
- When you lose time on a trap that the code does not show, propose a line
  for that file. Do not add it without asking.

## Git

- Commit only when I ask explicitly. Otherwise leave the changes in the
  working tree and ask me to review them locally before any commit. This
  also covers amend, squash and rebase.

@~/.claude/CLAUDE-private.md
