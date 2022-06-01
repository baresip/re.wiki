### Create/Prepare PRs for new Release (re/rem/retest/baresip)
- [ ] Bump version
  - [ ] `CMakefile`
  - [ ] `Makefile`
  - [ ] `debian/changelog`
- [ ] Update `CHANGELOG.md` (use `Draft a new release`, fill a dummy release tag version and `Auto-generate Release notes` - don't save!)
- [ ] Check ABI compatibility (only `re` and `rem` for now)
  - [ ] `CMakefile` (Bump PROJECT_SOVERSION)
  - [ ] `Makefile` (Bump ABI_MAJOR)
- [ ] All tests green? [re/retest/rem/baresip]

### Release
- [ ] Merge all Release PRs
- [ ] Create new Release Tags -> `Draft a new release` and finally Auto-generate Release notes and save
