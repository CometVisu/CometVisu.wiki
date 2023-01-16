The workflow is orientated on "gitflow" (cf. also <http://nvie.com/posts/a-successful-git-branching-model/>)

Folling that, there are a two important branches that everyone should know about:
* `master`
* `develop`

The `master` branch will only be used for the most up-to-date release (latest). The `develop` branch will contain all the latest development that is ready to be tested. Following that, `develop` should always stay in a useable state. All pull requests during development should also be done against `develop`.

The development itself should happen in `feature` branches. These can contain any name (except `master`, `develop`, `release-*` or `hotfix-*`).

For legacy releases special branches are created named `release-x.y`. Those are used to backport bugfixes to older releases or to update the documentation for that release.

The release numbering uses three numbers with a special meaning `MAJOR.MINOR.PATCH`.

The workflow for releasing an new major or minor version should be like this.

1. create a new `release-MAJOR.MINOR` branch if it does not exist based on the current master branch.
2. merge `develop` into 'master`
3. check the version in `package.json` in `master` branch, change it to the new release version if neccessary.
4. create a new tag in the master branch for the release