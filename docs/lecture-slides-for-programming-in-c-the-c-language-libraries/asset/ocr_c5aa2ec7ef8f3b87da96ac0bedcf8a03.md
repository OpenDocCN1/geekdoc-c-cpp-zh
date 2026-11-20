+   To show changes between the working tree and the index (i.e., what could be staged but has not yet been) for files/directories `$path...` (which defaults to all files/directories), use a command of the form:
+   
+   `git diff [options] [$path...]`

+   To show changes between the index and the named commit `$commit` (which defaults to `HEAD`) for the files/directories `$path...` (which defaults to all files/directories), use a command of the form:
+   
+   `git diff [options] --cached [$commit] -- \
+   [$path...]`

+   To show changes between the working tree and the named commit `$commit` (which defaults to `HEAD`) for the files/directories `$path...` (which defaults to all files/directories), use a command of the form:
+   
+   `git diff [options] [$commit] -- [$path...]`

+   To show changes between two arbitrary commits `$commit1` and `$commit2` for the files/directories `$path...`, use a command of the form:
+   
+   `git diff [options] $commit1 $commit2 -- \
+   [$path...]`