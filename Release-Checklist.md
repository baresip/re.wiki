### Create/Prepare PRs for new Release (re/rem/retest/baresip)
- [ ] Bump version
  - [ ] `CMakefile`
  - [ ] `Makefile`
  - [ ] `debian/changelog`
- [ ] Update `CHANGELOG.md`
  - Click `Draft a new release` on Release page
  - Fill a dummy release tag
  - Press `Auto-generate Release notes` - **don't save now!**
- [ ] Check ABI compatibility (only `re` and `rem` for now)
  - [ ] `CMakefile` (Bump PROJECT_SOVERSION)
  - [ ] `Makefile` (Bump ABI_MAJOR)
- [ ] All tests green? [re/rem/retest/baresip]

### Release
- [ ] Merge all Release PRs
- [ ] Create new Release Tags -> `Draft a new release` and finally Auto-generate Release notes and save
