### Create/Prepare PRs for new Release (re/baresip)
- [ ] Update `CHANGELOG.md`
  - Click `Draft a new release` on Release page
  - Fill a new release tag version and title (like v2.4.0)
  - Press `Generate release notes` 
  - **Save as draft** (don't publish yet)
  - Copy release notes to `CHANGELOG.md`
- [ ] Update `debian/changelog`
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
- [ ] Publish draft Releases (follow the same order)
  - Maybe `Generate Release notes` is needed to update (delete last notes first)

### After Release
- [ ] Bump main branch versions with PRE Release identifier `-dev`
  - `CMakeLists.txt`
  - `include/baresip.h` (baresip only)


### Release schedule


- ~v3.6.0 18. Oct (@alfredh)~
- ~v3.7.0 22. Nov (@cspiel1)~
- ~v3.8.0 27. Dec (@sreimers)~
- ~v3.9.0 31. Jan (@alfredh)~
- v3.10.0 6. Mar (@cspiel1)
- v3.11.0 10. Apr (@sreimers)
