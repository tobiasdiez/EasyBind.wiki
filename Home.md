Create new release

1. Change version in `Readme.md`
   - Increase release version (should be of the form `2.0.0`)
   - Increase snapshot version (should be release + 0.0.1)
2. Change version `build.gradle`
   - Increase version (should be of the form `2.0.0`), and remove "-SNAPSHOT" part
2. Update changelog: replace `[Unreleased]` by correct version and release date, and add 
   ```
   ## [Unreleased]
   ### Added
   ### Changed
   ### Removed
   ```
   to the top.

3. Commit with commit message of the form "Release 2.1.0"
4. Push
5. Create Github release: https://github.com/tobiasdiez/EasyBind/releases/new
   - Create new tag
   - Copy changelog
   - Add at the end
      ```
      ### External contributor
      Special thanks to @...
      ```
6. Increase version and append snapshot in build gradle, e.g. "2.1.1-SNAPSHOT"
7. Commit with message "Back to snapshot mode"
8. Push
