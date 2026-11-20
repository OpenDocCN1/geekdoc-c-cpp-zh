# Removing Files

To remove the files/directories $path... from the working tree and the index, use a command of the form:

```
git rm [options] $path...
```

Some commonly-used options include:

| Option | Description |
| :--- | :--- |
| -f | override the up-to-date check |
| -r | if the given path is a directory, recursively remove files below it |

To remove the directory src and all files and directories beneath it from the working tree and index, type:

```
git rm -r src
```

To remove the files README and LICENSE from the working tree and index, type:

```
git rm README LICENSE
```