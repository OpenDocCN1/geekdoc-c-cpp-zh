# Syntax:

Here is the simple syntax to put any Shell command in between back quotes:

# Example:

```
var=`command`
```

# Example:

Following would execute date command and produced result would be stored in DATA variable.

```
DATE=`date`
```

```
echo "Current Date: $DATE"
```

This would produce following result:

```
Current Date: Thu Jul 2 05:28:45 MST 2012
```

# UNIX - SHELL INPUT/OUTPUT REDIRECTIONS

Most Unix system commands take input from your terminal and send the resulting output back to your terminal. A command normally reads its input from a place called standard input, which happens to be your terminal by default. Similarly, a command normally writes its output to standard output, which is also your terminal by default.

# Output Redirection

The output from a command normally intended for standard output can be easily diverted to a file instead. This capability is known as output redirection:

If the notation > file is appended to any command that normally writes its output to standard output, the output of that command will be written to file instead of your terminal:

Check following who command which would redirect complete output of the command in users file.

```
[amrood]$ who > users
```

Notice that no output appears at the terminal. This is because the output has been redirected from the default standard output device (the terminal) into the specified file. If you would checkusers file then it would have complete content:

```
[amrood]$ cat users
```

```
oko tty01 Sep 12 07:30
```

```
ai tty15 Sep 12 13:32
```