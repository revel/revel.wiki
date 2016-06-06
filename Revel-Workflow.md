## GitHub Issues

We use GH Issues primarily for reporting & fixing bugs and discussing & implementing features.

We'll use the following workflow to identify priorities and next steps for any issues filed. Some issues will require more planning and discussion while others will have a clear solution leading to a mergeable PR.

### Labels

We organize and prioritize issues with labels.

- effort level
  - `effort-minutes`
    Will take up to 60 minutes to implement.
  - `effort-hours`
  - `effort-days`
  - Issues any larger should be broken up into smaller items, we should never accept issues this large; too much uncertainty/risk
- priority level (http://en.wikipedia.org/wiki/MoSCoW_method)
  - `priority-could`
  - `priority-should`
  - `priority-must`
- accepted status
  - `accepted` The core team has accepted the PR for release or RFC for implementation.
    - `contributor ready` We may `accept` an RFC, but not be able to implement it ourselves soon. This label allows for our community to code a solution.
  - `declined` The core team has decided not to accept the RFC or PR into Revel.
  - `wrong branch` A PR did not target the `develop` branch.
- `needs RFC`
  If so, someone must take ownership of drafting the RFC. This should replace the current `feature` and `enhancement` labels. I feel like `bug`s should have their own RFC format to include reproduction steps, expect outcome vs actual, tested versions, etc. `support` labels should not be needed anymore if we force everyone to use stackoverflow.com.
- `discuss` status
  - `waiting for reply` Often, we need more details from the contributor and this allows us to acknowledge that we have handled the issue as far as we can.
- `needs testing` status
 - Applies to pull requests and marks a PR as pending further testing before being merged.
- topic categories
  - `#controller`
  - `#log`
  - `#template`
  - `#modules`
  - `#docs`
  - `#cache`
  - `#config`
  - `#build`
  - `#jobs`
  - `#routing`
  - `#session`
  - `#static`
  - `#runtime`
  - etc

### Reviewing Pull Requests

A valid PR will:
- target `develop` branch
- provide needed details to verify that real value is being added
 - for bugs, steps to reproduce are required
 - for enhancements, [an RFC](https://github.com/revel/rfcs) is often required for significant changes
- be properly labelled by a team member (see labels in above list)

#### Incorrect Branch Targeted by PR

Unfortunately, most PR's target the wrong branch and GitHub does not allow us to easily correct the issue. We need to notify the contributor of the problem:
```
@`CONTRIBUTING_USERNAME` thanks for contributing to Revel!

Please target the `develop` branch per [Revel's Contributing Guidelines](https://github.com/revel/revel/blob/master/CONTRIBUTING.md#how-revel-is-developed).
```

If the PR is addressing a bug, make sure to set clear expectations on what we need in order to accept the PR:
```
After that, please provide steps to reproduce the issue so we can ensure the problem you are attempting to solve is working as expected.
```

Always show gratitude for their effort~
```
Thank you!
```

Finally:
- set the PR's milestone to `Backlog` (if the contributor never corrects the issue, we may want to manually retarget the PR ourselves in order to improve Revel)
- prepend the issue's title with `[RETARGET]`.
- label the issue with `wrong-branch` and `waiting for reply`


## Releasing

### Major/Minor Releases

1. Test `develop` branch in repo {`revel`, `cmd`, `config`, `modules`, `cron`}
 - Update release build date in `revel/version.go`
 - Manually test Samples and unit tests
 - Update `README.md` necessary thing for current release
 - Push `develop` branch and Confirm Travis CI build pass
2. Merge and Create Release tag
 - Merge them to respective `master` branch in order (important)
   - { `cron`, `modules`, `config`, `cmd`, `revel` }
 - Tag `master` branch according to [Semantic Versioning](http://semver.org)
   - Repo's {`revel`, `cmd`, `config`, `modules`, `cron`, `samples`, `heroku-buildpack-go-revel`}
 - Add Release notes to `revel/revel` repo, please refer [previous release notes](https://github.com/revel/revel/releases/tag/v0.13.0) for guidance 
   - Cover instructions to transition any breaking changes
3. Update Revel Website `revel.github.io`
 - Update `_data/version.yaml` for release
 - Manual matches new release changes 
 - Finally merge `develop` branch into master
 - Tag `master` branch according to [Semantic Versioning](http://semver.org)
4. Announce Release
 - Reddit /r/golang
 - Golang-nuts mailing list
 - Revel mailing list
 - Revel IRC (freenode#revel)

### Patch Releases
1. Confirm submitted issue/pull request is truly a critical issue
2. Create patch branch for next patch version e.g. `patch-0.9.1`
3. Commit one or more fixes for the patch release
4. Test for regression issues and working solutions
5. Release patch
 - Draft release
 - Merge to `master`
 - Tag patch version
 - Delete patch branch