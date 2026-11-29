This would take you in bca. To confirm the residing directory use pwd command.

```
$pwd
/usr/user1/bca
```

# Example 2: $cd

cd command without any argument change over to the current user's home directory.

```
$pwd
/usr/usr1
```

# THE RMDIR COMMAND (REMOVING A DIRECTORY)

It removes the specified empty directory.

# Syntax: rmdir [options] <directory name>

# Example 1: $ rmdir vdc

The above command removes vdc directory if it is empty. Otherwise it gives the message saying that it is not empty.

# Example 2: $rmdir -p vdc/bca/ivsem/unix

The unix directory is removed if it is empty. On removing the unix directory if the ivsem directory falls empty then it is removed. On removing the ivsem directory if the bca directory falls empty then it is removed and so on. This process stops when rmdir bumps into a non-empty parent directory.

# Options:

+   - -r will remove all files even if directory is not empty.
+   - -p will remove directories and any parent directories that are empty.
+   - -s will suppress standard error messages caused by -p.

# FILE RELATED COMMAND

# THE TOUCH COMMAND (CREATING EMPTY FILES)

# Syntax: touch <filename(s)>

# Example 1: $touch file1

This creates a file called 'file1' of size zero bytes. The touch command doesn't allow you to store anything in a file.

# Example 2: $touch file1 file2 file3 file4

This creates more than one empty file.