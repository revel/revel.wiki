## Major/Minor Releases

1. Test `develop` branch
 - Manually test Samples and unit tests
 - Confirm Travis CI tests pass
2. Draft Release
 - Tag master according to [Semantic Versioning](http://semver.org)
 - Add notes to match our common release format
3. Readme.md
 - Update current version number
4. Update Revel Website
 - Update godocs to new release code
 - Manual matches new release changes
5. Publish Drafted Release
 - Merge `develop` branch to `master` branch
6. Announce Release
 - Reddit /r/golang
 - Golang-nuts mailing list
 - Revel mailing list
 - Revel IRC (freenode#revel)

## Patch Releases
1. Confirm submitted issue/pull request is truly a critical issue
2. Create patch branch for next patch version e.g. `patch-0.9.1`
3. Commit one or more fixes for the patch release
4. Test for regression issues and working solutions
5. Release patch
 - Draft release
 - Merge to `master`
 - Tag patch version
 - Delete patch branch