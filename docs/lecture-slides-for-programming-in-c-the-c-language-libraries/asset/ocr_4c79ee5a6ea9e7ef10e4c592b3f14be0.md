# # Removing Untracked Files and Directories

+   - To remove all untracked files in the working tree, use a command of the form:
+     `git clean [options]`

+   - Some commonly-used options include:

| Option | Description |
| :--- | :--- |
| -d | remove untracked directories in addition to untracked files |
| -f | force removal of files |
| -i | enable interactive mode |
| -n | show what would be done without actually doing anything |
| -x | do not use standard ignore rules (such as those specified in .gitignore files) |

+   - To remove all untracked files and directories in the working tree excluding those ignored by Git, type:
+     `git clean -d -f`

+   - To remove all untracked files and directories in the working tree including those ignored by Git, type:
+     `git clean -d -f -x`