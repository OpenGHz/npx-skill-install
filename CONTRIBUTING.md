# Contributing

Thanks for your interest in improving **npx-skill-install**! This is a small,
script-driven agent skill, so contributions are easy to test.

## Project layout

- `npx-skill-install/SKILL.md` — the workflow and triggering metadata an agent reads.
- `npx-skill-install/scripts/*.sh` — the bundled bash helpers.

## Development setup

No build step is required. You need `bash` and `node`/`npx` (the `skills` CLI is
fetched on first use).

```bash
git clone https://github.com/OpenGHz/npx-skill-install.git
cd npx-skill-install
```

## Making changes

- **Scripts:** keep them POSIX-friendly bash, dependency-free (no `jq` etc.), and
  non-destructive by default. `check-skills-setup.sh` must stay read-only.
- **SKILL.md:** keep the description specific so the skill triggers reliably; keep the
  body focused on the *check → link → install → verify* workflow.
- Avoid hard-coding machine-specific absolute paths; use `$HOME`, `~`, or placeholders.

## Testing before a PR

```bash
# Syntax check
bash -n npx-skill-install/scripts/check-skills-setup.sh
bash -n npx-skill-install/scripts/setup-symlinks.sh

# Smoke test (read-only; safe to run anywhere)
bash npx-skill-install/scripts/check-skills-setup.sh

# Symlink logic without touching the filesystem
bash npx-skill-install/scripts/setup-symlinks.sh --dry-run
```

Running [ShellCheck](https://www.shellcheck.net/) on the scripts is appreciated if
you have it available.

## Commit & PR conventions

- Write clear, imperative commit messages (e.g. `fix: resolve symlink chains`).
- Keep PRs focused; describe what changed and how you tested it.
- Update `CHANGELOG.md` under `Unreleased` for user-facing changes.

By contributing, you agree your contributions are licensed under the [MIT License](LICENSE).
