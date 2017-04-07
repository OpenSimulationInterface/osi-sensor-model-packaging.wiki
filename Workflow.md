# Workflow for Updating referenced OSI release

The OSI release to be used for a given OSMP release is referenced as a
git submodule.  In order to update the commit that is referenced, the
common git submodule workflow is applicable:

1. Change to the `examples/open-simulation-interface` subdirectory.
2. Fetch commits from the github repository: `git fetch`
3. Checkout the version you want to use, e.g.: `git checkout master` or `git checkout v2.2.0`
4. Change back to the main directory.
5. Add the changes: `git add examples/open-simulation-interface`
6. Commit the changes: `git commit`

