These instructions are only relevant for the maintainers of the project as they describe the process of creating a release.

# Prequesites

Make sure that the npm is up to date:

1. Check out the latest code in a clean directory (or `git fetch --all --prune` in the usual clean directory)  
1. Switch to the branch for the new release, like `git checkout -b release-0.x` (Bugfix releases like `0.x.y` will only be shown by the Git tag that will be created by the GitHub release mechanism).  
When working locally it might look like `git checkout -b release-0.x.y upstream/release-0.x` 
1. `npm install`

# Update ChangeLog

1. Fetch the commit messages: `grunt changelog`  
1. When asked enter the personal GitHub token (cf. https://help.github.com/articles/creating-an-access-token-for-command-line-use/)  
1. Open `ChangeLog.tmp` and transfer the relevant data to `ChangeLog`
1. `git add ChangeLog; git commit; rm ChangeLog.tmp; git push`

## Hint:
GitHub Issues since a certain date can be shown e.g. by `is:issue  is:closed updated:>2017-04-09`

# Bump version

**TODO**

1. `grunt bump:patch --dry-run` for x.y.z+1 or `grunt bump:minor --dry-run` for x.y+1.0 or `grunt bump --setversion=0.11.0-RC1 --dry-run`

# Make release

1. `grunt release`  
1. `git add source/version; git commit; git push`  

# Publish release

1. Go to https://github.com/CometVisu/CometVisu/releases and edit texts
1. Mark `This is a pre-release` when necessary
1. Finally click on "make release"

# Sync with master

# Communicate

Post release Messages to:

1. Homepage: http://cometvisu.org/  
1. KNX User Forum: https://knx-user-forum.de/forum/supportforen/cometvisu/35732-neuestes-cometvisu-release  
1. Facebook: https://www.facebook.com/CometVisu/  
1. Google+: https://plus.google.com/+CometvisuOrgProject
2. Wikipedia: https://de.wikipedia.org/wiki/CometVisu