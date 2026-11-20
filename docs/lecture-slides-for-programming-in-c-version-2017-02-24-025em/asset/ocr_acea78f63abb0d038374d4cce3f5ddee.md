+   - To fetch changes from the remote $remote (which normally defaults to origin), use a command of the form:
+     `git fetch [$remote]`
+   - A fetch operation gathers any commits from the target branch that do not exist in current branch, and stores them in the local repository.
+   - It is always safe to perform a fetch in sense that no conflicts can arise, since no merge is attempted.
+   - By fetching frequently, one can keep their local repository up to date without being forced to merge.