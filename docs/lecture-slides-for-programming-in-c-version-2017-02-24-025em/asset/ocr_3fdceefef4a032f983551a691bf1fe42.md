# Tracking Empty Directories

+   - The current implementation of `git` does not allow empty directories to be tracked.

+   - The best workaround for this problem is to create a `.gitignore` file in the directory that ignores all files except the `.gitignore` file itself.

+   - Such a `.gitignore` file might look like the following:
+   
+     # First, ignore everything in this directory.
+     *
+     # Now, override the preceding rule and force
+     # the .gitignore file not to be ignored.
+     !.gitignore

+   - This is not a perfect solution as it requires that the “empty” directory contain one file (namely, a `.gitignore` file) and this file be committed to the repository.