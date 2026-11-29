Above example would not print anything. You cannot use the unset command to unset variables that are marked readonly.

# VARIABLE TYPES

When a shell is running, three main types of variables are present:

+   Local Variables: A local variable is a variable that is present within the current instance of the shell. It is not available to programs that are started by the shell. They are set at command prompt.

+   Environment Variables: An environment variable is a variable that is available to any child process of the shell. Some programs need environment variables in order to function correctly. Usually a shell script defines only those environment variables that are needed by the programs that it runs.

+   Shell Variables: A shell variable is a special variable that is set by the shell and is required by the shell in order to function correctly. Some of these variables are environment variables whereas others are local variables.

# UNIX - SPECIAL VARIABLES

Previous tutorial warned about using certain nonalphanumeric characters in your variable names. This is because those characters are used in the names of special Unix variables. These variables are reserved for specific functions.

For example, the $ character represents the process ID number, or PID, of the current shell:

```
[amrood]$echo $$
```

Above command would write PID of the current shell:

29949

The following table shows a number of special variables that you can use in your shell scripts:

| Variable | Description |
| --- | --- |
| $0 | The filename of the current script. |
| $n | These variables correspond to the arguments with which a script was invoked. Here n is a positive decimal number corresponding to the position of an argument (the first argument is $1, the second argument is $2 and so on). |
| $# | The number of arguments supplied to a script. |
| $* | All the arguments are double quoted. If a script receives two |