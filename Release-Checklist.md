### Create/Prepare PRs for new Release (re/rem/retest/baresip)
- [ ] Bump version
  - [ ] `CMakefile`
  - [ ] `Makefile`
  - [ ] `debian/changelog`
- [ ] Update `CHANGELOG.md` (use https://github.com/baresip/re/releases/new and Auto-generate Release notes - do not save now)
- [ ] Check ABI compatibility (only `re` and `rem` for now)
  - [ ] `CMakefile` (Bump PROJECT_SOVERSION)
  - [ ] `Makefile` (Bump ABI_MAJOR)
- [ ] All tests green? [re/retest/rem/baresip]

### Release
- [ ] Merge all Release PRs
- [ ] Create new Release Tag -> https://github.com/baresip/re/releases/new and finally Auto-generate Release notes
