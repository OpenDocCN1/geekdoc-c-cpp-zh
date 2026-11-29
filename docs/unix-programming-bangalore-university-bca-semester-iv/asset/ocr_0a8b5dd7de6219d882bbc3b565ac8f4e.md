```
#!/bin/sh

NAME="Zara Ali"
echo $NAME
```

This would produce following value:

Zara Ali

# Read-only Variables

The shell provides a way to mark variables as read-only by using the readonly command. After a variable is marked read-only, its value cannot be changed.

For example, following script would give error while trying to change the value of NAME:

```
#!/bin/sh

NAME="Zara Ali"
readonly NAME
NAME="Qadiri"
```

This would produce following result:

/bin/sh: NAME: This variable is read only.

# Unsetting Variables

Unsetting or deleting a variable tells the shell to remove the variable from the list of variables that it tracks. Once you unset a variable, you would not be able to access stored value in the variable.

Following is the syntax to unset a defined variable using the unset command:

```
unset variable_name
```

Above command would unset the value of a defined variable. Here is a simple example:

```
#!/bin/sh

NAME="Zara Ali"
unset NAME
echo $NAME
```