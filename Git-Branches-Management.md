## Branch Category
* `master`: The default master branch. Source of Truth
* `develop`: Branch for developing new features. Created from `master`.
* `task`: Branch for developing new features. Created from `develop`. Merge into `develop` once finished.
* `bug`:  Branch for fixing bugs. Created from `develop`. Merge into `develop` once finished.
* `prepare`: Branch for preparing a new release. Created from `develop`. Merge into `develop` after preparation (update version, etc) is done.
* `release`: Branch for releasing a new version. Created from `develop`. Merge into `master` after regression test is done.
Note that `prepare` and `release` are only created during the release process by the release captain. 

## Branching Naming
If we have a project tracking system like [JIRA](https://www.atlassian.com/software/jira), the naming format is:
* For a task/bug branch: `{Branch Category}/{JIRA Ticket Number}/snake-case-name`. For example: `task/VABS-1234-ticket-description`
* For a release branch: `release/vMajor.Minor.Patch`: For example: `release/v2.1.1`

If we don't have a project tracking system, the naming format for task/bug is simpler:
* For a task/bug branch: `{Branch Category}/snake-case-name`. For example: `task/ticket-description`

Note that some conventions use name prefixes for each feature (task/bug) name. For example: `bz/task/VABS-1234-ticket-desciption`.
The benefit is that it is easier to identify the developer for a large team. I think we don't need to do it at this stage.

## Branches Management

