1. Ensure version numbers in `Source/CmakeLists.txt` are up-to-date.
2. Update `Release Notes`.
3. The release CI process runs when a new tag is created, but the GitHub release must already exist, so the best way to trigger a release is to:

   - a. Draft the release from https://github.com/artoolkitx/artoolkitx/releases/new
   - b. Type a new tag name into the tag field using just the release version number as the tag name, e.g. `1.2.34`.
   - c. Choose "create new tag on publish".
   - d. Release target branch is `master`.


4. Use release version number as the release name, paste the top of the `Release Notes` into the release description, and then click "Publish".
5. After the CI has run, check that packages have been uploaded for all platforms. Linux adds a bunch of packages, the other platforms a single file.