The workflow is orientated on "gitflow" (cf. also <http://nvie.com/posts/a-successful-git-branching-model/>)

Folling that, there are a two important branches that everyone should know about:
* `master`
* `develop`

The `master` branch will only be used for official releases. The `develop` branch will contain all the latest development that is ready to be tested. Following that, `develop` should allways stay in a useable state. All pull requests during development should also be done against `develop`.

The development itself should happen in `feature` branches. These can contain any name (except `master`, `develop`, `release-*` or `hotfix-*`).

For release management special branches will created by the maintainers following the name `release-*` or `hotfix-*` - just as described in the document link above.