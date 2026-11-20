+   - To show the commit history of the files/directories `$path...`, use a command of the form:
+     `git log [options] [$path...]`

+   - If `$path...` is not specified, it defaults to all files and directories.

+   - Some commonly-used options include:

| Option | Description |
| :--- | :--- |
| `--since $date` | select commits more recent than date $date |
| `--until $date` | select commits older than date $date |
| `-$n` | select last $n$ commits |
| `-S $pattern` | select commits adding/removing string matching pattern $pattern |
| `--graph` | draw text-based graph of commit history |
| `--all` | consider all branches/remotes/tags |
| `--grep $pattern` | select only commits with message matching $pattern |