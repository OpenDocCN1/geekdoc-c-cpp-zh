A function can be specified as part of the variable name in the form function :: variable to reference a variable local to a specific routine, for example,

![](bbox=[0.106, 0.125, 0.396, 0.145])

```
(gdb) print main::i         Display contents of i in main
$4 = 25
(gdb) set var main::i=0     Set value of i in main
```

Note that attempting to set a variable in an inactive function (that is, a function that is not either currently executing or waiting for another function to return to continue its own execution) is an error and results in the following message:

![](bbox=[0.106, 0.295, 0.396, 0.315])

```
No symbol "var" in current context.
```

Global variables can be directly referenced as 'file' :: var. This forces gdb to access an external variable as defined in the file file and ignore any local variable of the same name in the current function.

Structure and union members can be accessed using standard C syntax. If datePtr is a pointer to a date structure, print datePtr->year prints the year member of the structure pointed to by datePtr.

Referencing a structure or union without a member causes the contents of the entire structure or union to be displayed.

You can force gdb to display a variable in a different format, for example hexadecimal, by following the print command with a / and a letter that specifies the format to use. Many gdb commands can be abbreviated with a single letter. In the following example, the abbreviation for the print command, which is p, is used:

![](bbox=[0.106, 0.64, 0.396, 0.66])

```
(gdb) set var i=35         Set i to 35
(gdb) p /x i               Display i in hexadecimal
$1 = 0x23
```

# Source File Display

gdb provides several commands that give you access to the source files. This enables you to debug the program without having to reference a source listing or open your source files in other windows.

As mentioned earlier, gdb maintains an idea of what the current line and file are. You've seen how you can display the area around the current line with the list command, which can be abbreviated as l. Each time you subsequently type the list command (or more simply, just press the Enter or Return key), the next 10 lines from the file are displayed. This value of 10 is the default and