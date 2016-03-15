<a id="branch-description"></a>
<h1 align="center">Branch Description</h1>
Branches|Description
:---|---:
**master**|Stable branch
**develop**|Unstable but reliable to some extent
**fix/ or feature/ or any-other-branch**|Temporary branches. Very unstable and Unreliable

<div align="right"><kbd><a href="#branch-description">⮬ back to top</a></kbd></div>

<a id="git-workflow"></a>
<h1 align="center">Git Workflow</h1>

- **DO NOT/NEVER** directly commit to **`master`**.
 - Only use `git merge --no-ff develop`
 - Then in `develop` branch `git merge master`.
- **DO NOT/NEVER** directly commit to **`develop`** branch unless it is a critical patch. Use feature/fix branches and go through PR and merge workflow.
 - Use feature/fix branches for adding new features or fixing existing code.
- Use naming convention such as `fix/` or `feature/` or `some-meaningful-name`.
 - e.g. `fix/README`, `feature/text-lib`
- Create a `-WIP` branch for the feature/fix branch and commit often.
 - Later rebase it into primary feature/fix branch with relevant commits.
- PR the feature/fix branch onto `develop` branch.
 - `git pull-request -b abhisekp/develop `
- Checkout the PR and merge into `develop`
 - `git co <PR-URL> # use http://hub.github.io`
- Only bump minor and patch version number in `develop` branch.
- Bump major version number after every merge commit from `develop` branch into `master` branch.

<div align="right"><kbd><a href="#branch-description">⮬ back to top</a></kbd></div>
<div align="right"><kbd><a href="#branch-description">⯅ back to prev</a></kbd></div>