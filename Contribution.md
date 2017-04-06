Always accepting contributions in Sidewinder, here's the layout for how the project is laid out.

** All Pull Requests (PR) must be made against the development branch only **

## Branches
Sidewinder has the following base branches:
1. master - current release
2. development - current snapshot (merged but unreleased features)
3. #<Issue Number> - issue under development

### Master Branch
Master branch is the current release branch, it's code is always synced with currently released artifacts. Any code commits to master are automatically published to Maven central using a CICD pipeline on Travis CI. 

Master branch of this project only accepts merges from ```development``` branch i.e. direct merges or code commits or pull requests against ```master``` are not accepted.

### Development Branch
This is an intermediate branch to validate and test features before they are released. Development branch is also gated like master and PR MUST pass build and unit tests before it can be merged with ```development```.

Once an appropriate number of features and bug fixes have been contributed a PR against ```master``` is made from the ```development``` branch which will release these features.

### PR Number Branch
These are branches that are opened per pull requests if a feature is being development on Sidewinder. The branch name must match the Issue number "#Number" and is the branch on which the feature should be development.

Once development is complete, the branch will be merged with ```development``` and this branch will be deleted.
