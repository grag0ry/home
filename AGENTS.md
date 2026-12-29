# home: dotfiles on GNU Make and m4

## Layout

- `dot.X` in the repo is `~/.X` after install. The Make functions (`install`,
  `m4`, `subdir`, `dl`) are in `common.mk`; read it before you change a
  Makefile.
- A new file is not installed until its Makefile has an `install` line, and a
  new directory needs a `subdir` line in the parent Makefile.
- `apps/` downloads or builds third-party programs. `dot.local/bin/` holds my
  own scripts.
- `dot.claude/CLAUDE.md` is not about this repo. It is the source of my global
  instructions, `~/.claude/CLAUDE.md`, and opencode reads it too. Edit it
  here, not in `~`, and keep the wording neutral to the tool.
- `win/` is not part of the Make build. `win/install.ps1` copies files from
  `dot.config/` and renders `dot.gitconfig.in` with its own set of `M4_CFG_*`
  macros. When you move a shared file or add a macro to `dot.gitconfig.in`,
  update `win/install.ps1` too.
- `win/zbarwrap.ps1` is UTF-16LE with CRLF. Keep the encoding.

## Configuration and templates

- `config.mk` holds the `CFG_*` flags of this machine and is not in git. Read
  it to see what is enabled; other machines have other flags.
- A new flag gets its default in `tools/makeconf.sh`; `make config` then adds
  it to `config.mk` and keeps the values already there.
- When a `*.in` file exists, edit it, not the generated file next to it. Add a
  new generated file to `.gitignore`.
- In templates the quotes are `<[` and `]>`, and a flag `CFG_X` is the macro
  `M4_CFG_X`. An empty flag is not defined: test it with `m4_ifdef`.
- m4 does not expand macros after a `#` on the same line.

## Build and install

- Install copies files, so an edit has no effect until install. Install one
  part with `make -C <dir> install`, and the files of the repo root with
  `make NOSUBDIR=1 install`. A plain `make install` replaces everything and
  can start long downloads and cargo builds.
- To try an install without touching `~`, add `DESTDIR=<tmp dir>`. Commands
  added with `install-cmd` (`bat`, `gsettings`) ignore it and change the real
  system.
- Do not run `make clean` or `make update` to test a change: they delete the
  downloads and the Rust toolchain in `apps/cargo`.
- Install first runs the previous uninstall script, which deletes the files it
  installed. Do not install a file that its application rewrites: the user's
  changes are lost.
- There are no tests. Run `shellcheck` on a changed script. For a template,
  build it with `make -C <dir> build` and read the result.

## Conventions

- Secrets and private settings stay out of git. They go into files that the
  installed ones include: `~/.gitconfig-private`,
  `~/.config/bash/env.private.bash`, `~/.claude/CLAUDE-private.md`.
- Colors are moonfly (`bluz71/vim-moonfly-colors`). The tmux, kitty, fzf and
  bat themes are downloaded; the others are maintained by hand.
- Commit subjects are short: `<area>: <change>`, for example
  `opencode: add moonfly theme`.
