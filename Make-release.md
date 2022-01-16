These instructions are only relevant for the maintainers of the project as they describe the process of creating a release.

# Prerequisite
 
1. Switch to the branch for the new release, like `git checkout -b release-0.x develop` (Bugfix releases like `0.x.y` will only be shown by the Git tag that will be created by the GitHub release mechanism).  
When working locally it might look like `git checkout -b release-0.x.y upstream/release-0.x` 
1. Change the version in the release branch in package.json to the release (e.g. remove the `-dev` suffix) to the target format `x.y.z`.
1. Push the branch / changes to the upstream repository

# Update ChangeLog

1. Make sure that node modules in the github action are up-to-date: `cd .github/actions/github; npm install; cd ../../../`
1. Run the release tagger locally in dryRun mode to get the changelog: `GITHUB_REPOSITORY=CometVisu/CometVisu GITHUB_TOKEN=<your-github-token> GITHUB_ACTION=test node .github/actions/github/index.js increase-build-tag true rc true`  
1. Copy the relevant data to `ChangeLog`
1. `git add ChangeLog; git commit; git push`

## Hint:
GitHub Issues since a certain date can be shown e.g. by `is:issue  is:closed updated:>2017-04-09`

# Make release candidate

1. Goto https://github.com/CometVisu/CometVisu/actions/workflows/tag_release_candidate.yml, click on "Run workflow" choose the release branch and start the workflow (For creating a real release goto: https://github.com/CometVisu/CometVisu/actions/workflows/tag_release.yml)

The CI will automatically create the release and publish it on github.

# Communicate

Post release Messages to:

1. Homepage: http://cometvisu.org/  
1. KNX User Forum: https://knx-user-forum.de/forum/supportforen/cometvisu/35732-neuestes-cometvisu-release  
1. Facebook: https://www.facebook.com/CometVisu/  
1. Google+: https://plus.google.com/+CometvisuOrgProject
2. Wikipedia: https://de.wikipedia.org/wiki/CometVisu