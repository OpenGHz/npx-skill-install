## Summary

Briefly describe what this PR changes and why.

## Type of change

- [ ] Bug fix
- [ ] New feature
- [ ] Documentation / metadata only
- [ ] Script behavior change

## How was this tested?

```bash
bash -n npx-skill-install/scripts/*.sh
bash npx-skill-install/scripts/check-skills-setup.sh
bash npx-skill-install/scripts/setup-symlinks.sh --dry-run
```

## Checklist

- [ ] Scripts stay dependency-free and non-destructive by default
- [ ] No machine-specific absolute paths added
- [ ] `CHANGELOG.md` updated under `Unreleased` (for user-facing changes)
