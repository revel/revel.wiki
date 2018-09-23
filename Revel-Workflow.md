## Revel Workflow

We use GH Issues primarily for reporting & fixing bugs and discussing 
& implementing features. Releases are put together using 
[waffle](http://waffle.io/revel/revel)

### Development
- [Branching and developing](Branches-Developing)

### Github Labels
- Github [Status Labels](StatusLabels-developing) 
- Github [Topic Labels](TopicsLabels-developing) 

### Reviewing Pull Requests

A valid PR will:
- target `develop` branch
- provide needed details to verify that real value is being added
 - for bugs, steps to reproduce are required
 - for enhancements, [an RFC](https://github.com/revel/rfcs) is often required for significant changes
- be properly labelled by a team member (see labels in above list)

#### Incorrect Branch Targeted by PR

If the PR is addressing a bug, make sure to set clear expectations on what we need in order to accept the PR:
```
After that, please provide steps to reproduce the issue so we can 
ensure the problem you are attempting to solve is working as expected.
A new unit test is always welcome
```

Always show gratitude for their effort~
```
Thank you!
```

Finally:
- set the PR's milestone to `Backlog` (if the contributor never corrects the issue,
 we may want to manually retarget the PR ourselves in order to improve Revel)


## Releasing

### Major/Minor Releases

These scripts are maintained in [revel/meta](https://github.com/revel/meta) in the /release folder

#### ./configure.sh  \<version\> \<min golang version\>

* creates configuration file
Example ./configure.sh v0.18.0 go1.8


#### ./prepare.sh

* checkout everything into a tmp working directory
* ensure that develop is up to date with master (git merge master)
* create the release branch from develop
* update the `revel/revel` changelog, readme, and version.go
* update the `revel/revel.github.io` version

#### edit

* make updates to the repos
* this is our chance to make any final changes before it goes to master
* manually tweak the changelog
* add any README updates

#### ./test.sh

* execute `go test` on `revel`, `cmd/revel`, `config`, `cron`
* execute `revel test` on `examples/booking` and `examples/chat`
* verify that everything passed (the script will fail if any exit non-zero)
    
#### ./changelog.sh > changes.md

* Echo commit messages to the changes.md

#### ./release.sh \<next version\>

* commit changes on `revel/revel`, `revel/revel.github.io`
* create release tag (on all repos)
* (?) add changelog notes to releases page (not sure if I can do this automatically)
* merge release branch to master
* merge master branch to develop
* update version in develop to next version
    * release: v0.15.0
    * next version: v0.16.0-dev
* commit new version to develop


#### ./push.sh

* push all of the commits, branches, tags
* makes the release LIVE
   
#### ./godeps.sh
Requires GDM to be installed (go get github.com/sparrc/gdm)

* Creates a GDM file list of dependencies 
* Do a commit of the meta repo and push the results to the server   
   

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

### Website Releases
We use feature branches and PRs to merge into `master`. There is no `develop` branch. Updating the website repo during a release is a manual process done to update latest release version and date. @shawncatz will write a dedicated script step in the `meta` repo to automate this soon.