+   To list all of the branches, use a command of the form:
+   `git branch [options]`

+   To create a branch $branch, use a command of the form:
+   `git branch [options] $branch`

+   To delete the (local) branch $branch, use a command of the form:
+   `git branch [options] -d $branch`

+   Some commonly-used options include:

| Option | Description |
|--------|-------------|
| -a | list both remote and local branches |
| -r | list or delete remote branches |
| -v | enable verbose mode for listing (use twice for extra verbose) |

+   When a new branch is created with `git branch`, this does not automatically checkout (i.e., switch to using) the new branch.