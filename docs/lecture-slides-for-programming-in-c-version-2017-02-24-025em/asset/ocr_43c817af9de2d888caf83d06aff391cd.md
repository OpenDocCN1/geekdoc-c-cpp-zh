# Merging Changes

+   - To merge changes from the branch `$branch` (which normally defaults to the upstream branch for the current branch) into the current branch, use a command of the form:
+   
+       `git merge [$branch]`

+   - To merge from the default branch, type:
+   
+       `git merge`

+   - Note that the merge direction is from the branch `$branch` into the current branch.

+   - It is advisable to ensure that any outstanding changes are committed before running `git merge` in order to reduce the likelihood of major difficulties in the case of a conflict.

+   - If a conflict arises, no commit will be performed and manual intervention is required to resolve the conflict.