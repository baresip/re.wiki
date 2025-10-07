### Check pending issues and pull requests
- [ ] Check if there are any issues which are blocking the release, set or update milestone if possible
  - https://github.com/baresip/re/issues
  - https://github.com/baresip/baresip/issues
  - https://github.com/baresip/baresip-apps/issues
- [ ] Check if there are any pull requests which fix major issues and have low risk, set/update milestone
  - https://github.com/baresip/re/pulls
  - https://github.com/baresip/baresip/pulls
  - https://github.com/baresip/baresip-apps/pulls

### Create/Prepare PRs for new Release (re/baresip/baresip-apps)
- [ ] Update `CHANGELOG.md`
  - Click `Draft a new release` on Release page
    - https://github.com/baresip/re/releases
    - https://github.com/baresip/baresip/releases
    - https://github.com/baresip/baresip-apps/releases
  - Fill a new release tag version and title (like v3.15.0)
  - Press `Generate release notes` 
  - **Save as draft** (don't publish yet)
  - Copy release notes to `CHANGELOG.md`
- [ ] Check/Inc version numbers
  - `CMakeLists.txt`
  - `include/baresip.h`
  - `mk/Doxyfile`
- [ ] Check ABI compatibility
  - `CMakeLists.txt` (Bump PROJECT_SOVERSION)
- [ ] Comment out PRE Release identifier `-dev`
  - `CMakeLists.txt`
- [ ] All tests green? [re, baresip]

### Release
- [ ] Merge PRs in this order
  - libre
  - baresip
  - baresip-apps
- [ ] Publish draft Releases (follow the same order)
  - Maybe `Generate Release notes` is needed to update (delete last notes first)

### After Release
- [ ] Bump main branch versions with PRE Release identifier `-dev`
  - `CMakeLists.txt`
  - `include/baresip.h` (baresip only)
- [ ] Update Release schedule below
- [ ] Optional step: Bump VCPKG version: https://github.com/microsoft/vcpkg/pull/43907


### Release schedule

- ~~v3.22.0 30. Apr (@cspiel1)~~
- ~~v3.23.0  4. Jun (@sreimers)~~
- ~~v3.24.0  9. Jul (@alfredh)~~
- ~~v4.0.0 6. Aug (@cspiel1)~~
- ~~v4.1.0 10. Sep (@sreimers)~~
- v4.2.0 15. Oct (@alfredh)
- v4.3.0 19. Nov (@cspiel1)
