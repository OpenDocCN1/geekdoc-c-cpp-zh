
To commit all staged changes, use a command of the form:

`git commit [options]`

Some commonly-used options include:

| Option | Description |
| --- | --- |
| `-a` | automatically stage any files that have been modified or deleted |
| `-m $message` | set message to $message |

To commit all staged changes with the message “Fixed overflow bug”, type:

`git commit -m "Fixed overflow bug"`

To commit all staged changes with the message “Fixed overflow bug”, automatically staging any files that have been modified or deleted, type:

`git commit -a -m "Fixed overflow bug"`

To display the status of the working tree, use a command of the form:

```
git [options] status
```

Some commonly-used options include:

| Option | Description |
| --- | --- |
| --long | give the output in long format (default) |
| --short | give the output in short format |

The information displayed by this command includes:

- paths (i.e., files and directories) that have differences between the index and the current HEAD commit, (i.e., what would be committed by running `git commit`)
- paths that have differences between the working tree and index as well as paths that are not tracked by Git (i.e., what could be committed by running `git add` before `git commit`)

To display the status of the working tree in long form, type:

```
git status
```

To show the commit history (which can be limited to a particular revision range $revision_range or files/directories $path...), use a command of the form:

```
git log [options] [$revision_range] [[--] $path...]
```

Some commonly-used options include:

| Option | Description |
| --- | --- |
| --since $date | select commits more recent than date $date |
| --until $date | select commits older than date $date |
| -$n | select last $n commits |
| -S $pattern | select commits adding/removing string matching pattern $pattern |
| --graph | draw text-based graph of commit history |
| --all | consider all branches/remotes/tags |
| --grep $pattern | select only commits with message matching $pattern |

- To show the commit history for the file README since 2016-01-01, type:
  
  ```
  git log --since 2016-01-01 README
  ```

- To show the commit history for all files between 2014-01-01 and 2014-12-31, type:
  
  ```
  git log --since 2014-01-01 --until 2014-12-31
  ```

- To show the commit history for all files in all branches with a text-based graph, type:
  
  ```
  git log --all --graph
  ```

- To show the commit history for all commits made since v1.0 until and including v2.0 (assuming that v1.0 and v2.0 exist), type:
  
  ```
  git log v1.0..v2.0
  ```

- To show changes between the working tree and the index (i.e., what could be staged but has not yet been) for files/directories `$path...` (which defaults to all files/directories), use a command of the form:
  
  `git diff [options] [$path...]`

- To show changes between the index and the named commit `$commit` (which defaults to `HEAD`) for the files/directories `$path...` (which defaults to all files/directories), use a command of the form:
  
  `git diff [options] --cached [$commit] -- \
  [$path...]`

- To show changes between the working tree and the named commit `$commit` (which defaults to `HEAD`) for the files/directories `$path...` (which defaults to all files/directories), use a command of the form:
  
  `git diff [options] [$commit] -- [$path...]`

- To show changes between two arbitrary commits `$commit1` and `$commit2` for the files/directories `$path...`, use a command of the form:
  
  `git diff [options] $commit1 $commit2 -- \
  [$path...]`

Some commonly-used options include:

| Option | Description |
| --- | --- |
| -b | ignore changes in amount of whitespace |
| -w | ignore all whitespace |
| --ignore-blank-lines | ignore blank lines |

To show all changes between the working tree and the index for all files/directories, type:

```
git diff
```

To show all differences between the working tree and the index for the file README, ignoring changes in amount of whitespace, type:

```
git diff -b README
```

## Finding Lines Matching a Pattern

To find all lines of text in the files $path... (which defaults to all files) in the working tree that satisfy the condition specified by the p_options, use a command of the form:

git grep [options] [p_options] -- [$path...]

### Some commonly-used options:

| Option | Description |
| --- | --- |
| -l | print only names of files with matches |
| -i | ignore case |
| --max-depth $depth | descend at most $depth levels of directories |
| -v | select non-matching lines |
| -F | patterns are fixed strings |
| -E | patterns are extended POSIX regular expressions |
| -e $pattern | specify pattern $pattern |
| --and | logical and |
| --or | logical or |
| --not | logical not |
| ( | for grouping logical operations |
| ) | for grouping logical operations |
| --cache | search in the index instead of the working tree |

- To search for the text “hello” in a case insensitive manner in all of the files in the working tree, type:
  
  git grep -i -e hello

- To print only the names of the files that match the pattern specified in the preceding example, type:
  
  git grep -i -e hello -l

- To find all of the files in the working tree with suffixes “.cpp” or “.hpp” that have lines containing either “#include <vector>” or “#include <list>”, type:
  
  git grep -e '#include <vector>' --or \
  -e '#include <list>' -- '*.cpp' '*.hpp'

- To perform the same search as the preceding example but in the index rather than the working tree, type:
  
  git grep --cache -e '#include <vector>' --or \
  -e '#include <list>' -- '*.cpp' '*.hpp'

## Removing Untracked Files and Directories

- To remove all untracked files in the working tree, use a command of the form:
  `git clean [options]`

- Some commonly-used options include:

| Option | Description |
| --- | --- |
| -d | remove untracked directories in addition to untracked files |
| -f | force removal of files |
| -i | enable interactive mode |
| -n | show what would be done without actually doing anything |
| -x | do not use standard ignore rules (such as those specified in .gitignore files) |

- To remove all untracked files and directories in the working tree excluding those ignored by Git, type:
  `git clean -d -f`

- To remove all untracked files and directories in the working tree including those ignored by Git, type:
  `git clean -d -f -x`

A .gitignore file specifies which files and directories are intentionally untracked and should be ignored by Git.

The purpose of a .gitignore file is to ensure that certain files not tracked by Git remain untracked.

The .gitignore file lists patterns specifying files that should be ignored by Git.

A “!” prefix negates a pattern.

A leading slash matches the directory containing the .gitignore file. For example, /hello.cpp matches hello.cpp but not some/subdirectory/hello.cpp.

The patterns in a .gitignore file apply to the directory containing the file as well as all directories below the file in the working tree.

The patterns in a .gitignore file at a higher level in the tree are overridden by patterns in a .gitignore file at a lower level.

A .gitignore file in the root directory of the working tree can be used to establish ignore defaults for the whole tree.

```
# ignore all object files
*.o
# ignore all library files
*.a
# ignore foobaz only in this directory
/foobaz
# ignore foo only in directory example
/example/foo
```

- A .gitattributes file is used to specify attributes for files/directories.
- For example, the determination of whether a file employs a binary or text format can be controlled via a .gitattributes file.
- An example of a .gitattributes file is as follows:
  ```
  # Consider all PNM files to be binary.
  *.pnm binary
  ```
- The settings in a .gitattributes file apply to the directory containing the file as well as all directories below the file in the working tree.
- The settings in a .gitattributes file at a higher level in the tree are overridden by settings in a .gitattributes file at a lower level.
- A .gitattributes file in the root directory of the working tree can be used to establish attribute defaults for the whole tree.
