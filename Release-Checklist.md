### Create/Prepare PRs for new Release (re/rem/baresip)
- [ ] Update `CHANGELOG.md`
  - Click `Draft a new release` on Release page
  - Fill a new release tag version and title (like v2.4.0)
  - Press `Auto-generate Release notes` 
  - **Save as draft** (don't publish yet)
  - Copy release notes to `CHANGELOG.md`
- [ ] Update `debian/changelog`
- [ ] Check/Inc version numbers
  - `CMakefile`
  - `Makefile`
  - baresip: invoke `make version`
  - `mk/Doxyfile`
- [ ] Check ABI compatibility (only `re` and `rem` for now)
  - `CMakefile` (Bump PROJECT_SOVERSION)
  - `Makefile` (Bump ABI_MAJOR)
- [ ] Comment out PRE Release identifier `-dev`
  - `CMakefile`
  - `Makefile`
- [ ] All tests green? [re/rem/retest/baresip]

### Release
- [ ] Merge PRs in this order
  - libre
  - librem
  - retest (needs only a version tag - no PR)
  - baresip
- [ ] Publish draft Releases (follow the same order)
  - Maybe `Auto-generate Release notes` is needed to update (delete last notes first)

### After Release
- [ ] Merge main branches to stable
  - re - https://github.com/baresip/re/compare/stable...main?expand=1
  - rem - https://github.com/baresip/rem/compare/stable...main?expand=1
  - retest - https://github.com/baresip/retest/compare/stable...main?expand=1
  - baresip - https://github.com/baresip/baresip/compare/stable...main?expand=1
- [ ] Bump main branch versions with PRE Release identifier `-dev`
  - `CMakefile`
  - `Makefile`
  - `include/baresip.h` (baresip only)