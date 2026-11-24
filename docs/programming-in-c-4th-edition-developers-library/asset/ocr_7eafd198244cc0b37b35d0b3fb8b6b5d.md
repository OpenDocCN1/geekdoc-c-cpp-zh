```
setDate (tomorrow, today.month, today.day + 1,
today.year);
else if ( today.month == December ) // end of year
setDate (tomorrow, January, 1, today.year + 1);
else // end of month
setDate (tomorrow, today.month + 1, 1, today.year);
return tomorrow;
}.
```

# Other Utilities for Working with Larger Programs

As briefly mentioned previously, the IDE can be a powerful tool for working with larger programs. If you still want to work from the command line, there are tools you might want to learn how to use. These tools are not part of the C language. However, they can help speed your development time, which is what it's all about.

Following is a list of tools you might want to consider when working with larger programs. If you are running Unix, you will find a plethora of commands at your disposal that can also help you in your development efforts. This is just the tip of the iceberg here. Learning how to write programs in a scripting language, such as the Unix shell, can also prove useful when dealing with large numbers of files.

# The make Utility

This powerful utility (or its GNU version gnumake) allows you to specify a list of files and their dependencies in a special file known as a Makefile. The make program automatically recompiles files only when necessary. This is based on the modification times of a file. So, if make finds that your source (.c) file is newer than your corresponding object (.o) file, it automatically issues the commands to recompile the source file to create a new object file. You can even specify source files that depend on header files. For example, you can specify that a module called datefuncs.o is dependent on its source file datefunc.c as well as the header file date.h. Then, if you change anything inside the date.h header file, the make utility automatically recompiles the datefuncs.c file. This is based on the simple fact that the header file is newer than the source file.

Following is a simple Makefile that you could use for the three-module example from this chapter. It is assumed here that you've placed this file in the same directory as your source files.

Click here to view code image

```
$ cat Makefile
SRC = mod1.c mod2.c main.c
```