# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Initial public release of the `npx-skill-install` agent skill.
- `SKILL.md` describing the *check → link → install → verify* workflow for
  installing skills with `npx skills`.
- `scripts/check-skills-setup.sh` — read-only diagnostic reporting installed skills
  and whether agent skills directories converge on one hub.
- `scripts/setup-symlinks.sh` — safely converges agent skills directories onto a
  shared hub (`~/.agents/skills` by default), with `--dry-run` and `--hub` options.
- Project documentation: README (English + Simplified Chinese), LICENSE (MIT),
  contributing guide, code of conduct, security policy, and repository hygiene files.
