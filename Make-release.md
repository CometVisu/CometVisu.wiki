These instructions are only relevant for the maintainers of the project as they describe the process of creating a release.

# Prerequisite

1. Make sure that your local `develop` branch is up to date with the upstream version, like `git co develop && git pull develop`
1. Switch to the master branch and update it `git co master && git pull master`
1. Create a legacy branch for the current master version (if it does not exist yet), like `git co -b release-x.y master && git push upstream` (Bugfix releases like `0.x.y` will only be shown by the Git tag that will be created by the GitHub release mechanismm for 
release-branch names we only use the first two version numbers, e.g. 0.12.4 => release-0.12).
1. Switch back to the master branch and merge the develop branch into it, like `git checkout master && git merge develop`. Solve eventual merge conflicts.
1. Change the version in the master branch in package.json to the release target format `x.y.z` (e.g. remove the `-dev` suffix).
1. Push the branch / changes to the upstream repository

# Update ChangeLog

1. Make sure that node modules in the github action are up-to-date: `cd .github/actions/github; npm install; cd ../../../`
1. Run the release tagger locally in dryRun mode to get the changelog: `GITHUB_REPOSITORY=CometVisu/CometVisu GITHUB_TOKEN=<your-github-token> GITHUB_ACTION=test node .github/actions/github/index.js increase-build-tag true rc true`  
1. Copy the relevant data to `ChangeLog`
1. `git add ChangeLog; git commit; git push`

## Hint:
GitHub Issues since a certain date can be shown e.g. by `is:issue  is:closed updated:>2017-04-09`

# Make release candidate

1. Goto https://github.com/CometVisu/CometVisu/actions/workflows/tag_release_candidate.yml, click on "Run workflow" choose the master branch and start the workflow (For creating a real release goto: https://github.com/CometVisu/CometVisu/actions/workflows/tag_release.yml)

The CI will automatically create the release and publish it on github.

## Hint:
Release Candidate creation is using the same tools / ci code as the creation of the nightly builds. The only difference is the version. So there is no need for a "test release candidate".

# Communicate

Post release Messages to:

1. Homepage: http://cometvisu.org/  
1. KNX User Forum: https://knx-user-forum.de/forum/supportforen/cometvisu/35732-neuestes-cometvisu-release  
1. Facebook: https://www.facebook.com/CometVisu/  
1. Google+: https://plus.google.com/+CometvisuOrgProject
2. Wikipedia: https://de.wikipedia.org/wiki/CometVisu

# Make legacy releases

For the rare case that a new release in a legacy version is needed, the process is mainly the same except that it is not done in the `master` branch but in a `release-x.y` branch. 

1. Checkout the legacy branch `git checkout release-x.y`
1. Commit, cherry-pick or merge the bugfixes that should be releases and update the last number in the version in package.json
1. Push the branch / changes to the upstream repository

Proceed with "Update changelog" settings from above and make sure that you do everything in the `release-x.y` branch instead of `master`.