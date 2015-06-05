The development workflow is a simplified version of the one used in [TEAMMATES](https://github.com/TEAMMATES/repo/blob/master/devdocs/process.md). The `master` branch always contains the latest stable code.

To provide a quick summary of the entire process:

1. Create an issue, or select one to handle. Get the go-ahead to do it from someone on the dev team.
2. Branch off `master`. The branch should be named "IssueX", where `X` is the number of the issue. It will be on your fork if you are not a collaborator, and on this repository otherwise.
3. Implement your changes. Run tests locally and ensure that there are no failures or style violations.
4. Push your changes to the branch.
5. Create a pull request to `master`.
    - The name of the PR should be in the format "TITLE #X", where `TITLE` is the title of the issue you selected, and `X` is its number.
    - The body of the PR should include the text "Fixes #X" [or something similar](https://github.com/blog/1506-closing-issues-via-pull-requests) to close the issue when the PR is merged.
    - You don't have to wait until your changes are ready to do this. Feel free to use the PR to discuss any difficulties you run into, or any clarification you need.
7. When ready, get someone on the dev team to review it.
8. The reviewer will merge it when he/she is satisfied.

Please refer to the TEAMMATES documentation [here](https://github.com/TEAMMATES/repo/blob/master/devdocs/process.md) for more details.

If you need any clarification on the workflow, you may also post in the [mailing list](https://groups.google.com/forum/#!forum/hubturbo-contributors).