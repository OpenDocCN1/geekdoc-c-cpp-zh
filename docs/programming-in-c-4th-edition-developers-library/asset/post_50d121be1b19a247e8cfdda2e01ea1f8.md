
OBJ = mod1.o mod2.o main.o
PROG = dbtst

$(PROG): $(OBJ)
	gcc $(OBJ) -o $(PROG)

$(OBJ): $(SRC)

A detailed explanation of how this Makefile works is not provided here. In a nutshell, it defines the set of source files (SRC), the corresponding set of object files (OBJ), the name of the executable (PROG), and some dependencies. The first dependency,

$(PROG): $(OBJ)

says that the executable is dependent on the object files. So, if one or more object files change, the executable needs to be rebuilt. The way to do that is specified on the following gcc command line, which must be typed with a leading tab, as follows:

gcc $(OBJ) -o $(PROG)

The last line of the Makefile,

$(OBJ): $(SRC)

says that each object file depends on its corresponding source file. So, if a source file changes, its corresponding object file must be rebuilt. The make utility has built-in rules that tell it how to do that.

Here's what happens the first time you run make:

Click here to view code image

```
$ make
gcc -c -o mod1.o mod1.c
	gcc -c -o mod2.o mod2.c
	gcc -c -o main.o main.c
	gcc mod1.o mod2.o main.o -o dbtst
	$
```

That's kind of nice! make compiled each individual source file and then linked the resulting object files to create the executable.

If you instead had an error in mod2.c, here's what the output from make would have looked like:

Click here to view code image

```
$ make
gcc -c -o mod1.o mod1.c
	gcc -c -o mod2.o mod2.c
	mod2.c: In function 'foo2':
mod2.c:3: error: 'i' undeclared (first use in this function)
mod2.c:3: error: (Each undeclared identifier is reported only once for each function it appears in.)
make: *** [mod2.o] Error 1
$
```

Here, make found there was an error in compiling mod2.c and stopped the make process, which is its default action.

If you correct mod2.c and run make again, here's what happens:

Click here to view code image

```
$ make
gcc -c -o mod2.o mod2.c
gcc -c -o main.o main.c
gcc mod1.o mod2.o main.o -o dbtest
$
```

Notice that make didn't recompile mod1.c. That's because it knew it didn't have to. Therein lies the real power and elegance of the make utility.

Even with this simple example, you can use the sample Makefile to start using make for your own programs. Appendix E, “Resources,” tells you where you can turn for more information on this powerful utility.

### The CVS Utility

This is one of several utilities for managing source code. It provides for automatic version-tracking of source code, and keeps track of changes that are made to a module. This allows you to re-create a particular version of a program if needed (either to roll back code or to re-create an older version for customer support), for example). With cvs (which stands for Concurrent Versions System), you “check out” a program (using the cvs command with the checkout option), make your changes to it, and then “check it back in” (using the cvs command with the commit option). This mechanism avoids the potential conflict that can arise if more than one programmer wants to edit the same source file. With cvs, programmers can be at multiple locations and can all work on the same source code over a network.

### Unix Utilities: ar, grep, sed, and so on

A wide assortment of commands available under Unix makes large program development easier and more productive. For example, you can use ar to create your own library. This is useful, for example, if you create a bunch of utility functions that you frequently use or want to share. Just as you linked your program with the -lm option whenever you used a routine from the standard math library, so too can you specify your own library at link time, using the option -llib. During the link edit phase, the library is automatically searched to locate functions that you reference from the library. Any such functions are pulled from the library and linked together with your program.

Other commands such as `grep` and `sed` are useful for searching for strings in a file or making global changes to a set of files. For example, combined with a little shell programming skills, you can easily use `sed` to change all occurrences of one particular variable name to another across a set of source files. The `grep` command simply searches a file or files for a specified string. This is useful for locating a variable or function in a set of source files, or a macro in a set of header files, for example. So the command

```
$ grep todaysDate main.c
```

can be used to search the file `main.c` for all lines containing the string `todaysDate`. The command

Click here to view code image

```
$ grep -n todaysDate *.c *.h
```

searches all source and header files in the current directory and displays each match preceded by its relative line number within the file (the use of the `-n` option). You have seen how the C language supports division of your program into smaller modules and incremental and independent compilation of those modules. Header files provide the “glue” between your modules when you use them to specify shared prototype declarations, macros, structure definitions, enumerations, and so on.

If you are using an IDE, managing multiple modules in a program is straightforward. The IDE application keeps track of the files that need to be recompiled when you make changes. If you’re instead using a command-line compiler, like `gcc`, you either have to keep track of the files that need to be recompiled yourself, or you should resort to a tool such as `make` to automatically keep track for you. If you are compiling from the command line, you’ll want to look into other tools that can help you search your source files, make global changes to them, and create and maintain program libraries.

## 15. Input and Output Operations in C

All reading and writing of data up to this point has been done through your output window, otherwise known as the console or terminal. When you wanted to input some information, you either used the `scanf()` or `getchar()` functions. All program results were displayed in your window with a call to the `printf()` function.

The C language itself does not have any special statements for performing input/output (I/O) operations; all I/O operations in C must be carried out through function calls. These functions are contained in the standard C library. This chapter covers some additional input and output functions as well as how to work with files. Topics covered include

- Covering basic I/O with `putchar()` and `getchar()`
- Maximizing `printf()` and `scanf()` with flags and modifiers
- Redirecting input and output from files
- Using file functions and pointers. Recall the use of the following `include` statement from previous programs that used the `printf()` or `scanf()` function:

```
#include <stdio.h>
```

This include file contains function declarations and macro definitions associated with the I/O routines from the standard library. Therefore, whenever using a function from this library, you should include this file in your program.

In this chapter, you learn about many of the I/O functions that are provided in the standard library. Unfortunately, space does not permit lengthy details about these functions or discussions of each function that is offered. Refer to Appendix B, “The Standard C Library,” for a list of most of the functions in the library.

### Character I/O: getchar() and putchar()

The `getchar()` function proved convenient when you wanted to read data a single character at a time. You saw how you could develop a function called `readLine()` to read an entire line of text that the user inputted. This function repeatedly called `getchar()` until a newline character was read.

There is an analogous function for writing data a single character at a time. The name of this function is `putchar()`.

A call to the `putchar()` function is quite simple: The only argument it takes is the character to be displayed. So, the call

```
putchar (c);
```
