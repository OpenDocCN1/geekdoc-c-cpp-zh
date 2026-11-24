```
$4 = 1
```

You'll see an example of a structure a little later. To complete this first example with gdb, you need to learn how to get out. You can do that with the quit command:

Click here to view code image

```
(gdb) quit
The program is running. Exit anyway? (y or n) y
$
```

Even though the program had an error, technically speaking, it was still active inside gdb; the error merely caused your program's execution to be suspended, but not terminated. That's the reason gdb asked for confirmation about quitting.

# ## Working with Variables

gdb has two basic commands that allow you to work with variables in your program. One you've seen already is print. The other allows you to set the value of a variable. This is done with the set var command. The set command actually takes a number of different options, but var is the one you want to use to assign a value to a variable:

Click here to view code image

```
(gdb) set var i=5
(gdb) print i
$1 = 5
(gdb) set var i=i*2        You can write any valid expression
(gdb) print i
$2 = 10
(gdb) set var i=$1+20      You can use so-called "convenience variables"
(gdb) print i
$3 = 25
```

A variable must be accessible by the current function, and the process must be active, that is, running. gdb maintains an idea of a current line (like an editor), a current file (the source file of the program), and a current function. When gdb starts up without a core file, the current function is main(), the current file is the one that contains main(), and the current line is the first executable line in main(); otherwise, the current line, file, and procedure are set to the location where the program aborted.

If a local variable with the specified name doesn't exist, gdb looks for an external variable of the same name. In the previous example, the function executing at the time the invalid access occurred was main(), and i was a variable local to main.