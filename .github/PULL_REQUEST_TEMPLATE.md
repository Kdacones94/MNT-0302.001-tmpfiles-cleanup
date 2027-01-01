## Summary
- Target Submodule / Repository: `Kdacones94/MNT-0302.001-tmpfiles-cleanup`
- Taxonomy ID (`[ACTION]-[SUBSYSTEM][TASK].[VARIANT]`): `MNT-0302.001`

## Checklist
- [ ] Script is idempotent and safe to re-run non-interactively
- [ ] `README.md` includes `category` and `script number` at the top and a `## Package Dependencies` section
- [ ] Required Debian packages are listed in `# Depends:` and `metadata/manifest.json`
- [ ] ShellCheck (`shellcheck -x bin/MNT-0302.001-tmpfiles-cleanup.sh scripts/hooks/post-commit`) and `bats tests/` pass
- [ ] `metadata/MANIFEST.sha256` is updated if tracked script or unit files changed
