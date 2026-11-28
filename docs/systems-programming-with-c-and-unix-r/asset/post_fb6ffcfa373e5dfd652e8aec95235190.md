
murky. The most common distinction involves interpretation versus compilation. Many scripting languages are purely interpretive, meaning that they analyze statements one at a time as they are reached in the script file. If the statement is valid for the language, then it is executed, and interpretation proceeds to the next line. However, some scripting languages perform a type of compilation, converting the entire script file to an intermediate form before beginning execution. Perl works in this way. If any statement in a Perl script is invalid, then the Perl interpreter will report the error before beginning execution. Both of these forms of execution can be contrasted with C program compilation, where the source code is compiled to machine code and saved in a separate file for execution. An advantage with scripting languages is that the compilation step is skipped, making the distribution and use of a script program simpler. A disadvantage is that script programs run more slowly than machine code because of the interpretation. In any case, the rest of this chapter will refer to scripts as programs, and all example script files will be assumed to have executable permission.

A common error encountered by novice script writers and users involves the correct path and spelling of the script interpreter on the first line. For example, consider the following code:

```
#!/usr/local/bin/perl
print "Hello from perl\n";
```

If this code is stored in a file named hello2.pl, then executing produces the following output:

```
ahoover@video> hello2.pl
hello2.pl: Command not found.
ahoover@video>
```

The error message is unfortunate, implying that the file hello2.pl could not be found. This is not the case. Instead, the problem is that the interpreter given on the first line in the script file could not be found. Usually this is because it was spelled incorrectly (as in this case), or the path is incorrect. The result is that the system does not know how to execute the script because it cannot find the script interpreter.

A large number of scripting languages have been developed that overlap in the ways they can be used. For example, consider the following python script:

```
#!/usr/bin/env python
print "Hello from python"
```

If this code is stored in a file named hello.py, then it can be executed as follows:

```
ahoover@video> hello.py
Hello from python
ahoover@video>
```

The following Bourne shell script does the same thing:

```
#!/bin/sh
echo "Hello from sh"
```

If this code is stored in a file named hello.sh, then it can be executed as follows:

```
ahoover@video> hello.sh
Hello from sh
ahoover@video>
```

A Perl script for accomplishing the same thing was shown in a previous example. The point is that there are many scripting languages and it is unlikely that a programmer will become proficient in all of them. This chapter is not intended to make the reader an expert with any individual scripting language. Instead, this chapter explores three examples in order to demonstrate how scripting languages can be used to save time for some programming tasks.

## 9.2 Shell Scripting

While shells are most commonly used interactively, they can also be used as programming environments. Shell scripting refers to the running of a script, as a program, on a shell. Certain aspects of system administration can often be accomplished more quickly using shell scripts. For example, account management, such as the making and deletion of accounts as well as the monitoring of account usage, can be simplified. Other popular uses for shell scripts include the configuration of applications during installation, and operations involving the management of large numbers of files.

There are many different shells, and each has its own scripting language. The three most popular shells are sh, csh, and ksh. In chronological order of development, sh is the oldest, and historically it was the default shell for the root user. The second oldest is csh, the syntax of which most closely resembles that of the C programming language. The ksh shell is the newest of the three and most rich in terms of the number of programming features it supports. In addition to these three, there are other derivative shells that have achieved notable popularity, such as tcsh (a derivative of csh) and bash (a derivative of sh). At the time of this writing, the default shell on most Unix systems is bash, with sh commonly linked to bash.

Different shell scripting languages can be thought of as different dialects of a human language. There are differences between all the dialects, but there is a great deal of commonality in the core syntax of all shell scripting languages. If a programmer is fluent with that core, then most shell scripts can be read and understood with at least some modicum of familiarity.

This section will focus on the Bourne shell (sh) scripting language. The Bourne-again shell (bash) scripting language is a superset of the sh scripting language, so the syntax discussed here is applicable to both. In order to explain how it is used, the primary features of the language will be discussed. Examples will highlight how it can be used to save time and effort to accomplish certain programming tasks.

### 9.2.1 Input/Output

The basic I/O statements for the Bourne shell are echo for displaying text and read for reading input from the keyboard. For example, consider the following code:

```
#!/bin/sh
echo Name a fruit?
read FRUIT
echo Vegetable?
read VEGGIE
echo $FRUIT and $VEGGIE are healthy foods
```

If this code is stored in a file named foods.sh, then it can be executed as follows:

```
ahoover@video> foods.sh
Name a fruit?
apple
Vegetable?
potato
apple and potato are healthy foods
ahoover@video>
```

The read statement takes all characters typed until the [ENTER] key is pressed and stores them into the given variable. For example:

```
ahoover@video> foods.sh
Name a fruit?
apple pie
Vegetable?
ice cream cake
apple pie and ice cream cake are healthy foods
ahoover@video>
```

The echo statement will print multiple arguments as demonstrated above. By default, echo eliminates redundant whitespace (spaces and tabs) and leaves a single space between arguments. For example:

```
ahoover@video> foods.sh
Name a fruit?
apple pie
Vegetable?
ice cream
cake
apple pie and ice cream cake are healthy foods
ahoover@video>
```

This is one of the shortcuts that shell programming provides. It is assumed that a programmer is most likely displaying text and would benefit from a default behavior where spacing was singularized. This behavior can be suppressed in the echo statement by enclosing the desired output within double quotes. The string of multiple words is then treated as a single argument. For example, the last line of the above program can be changed as follows:

```
echo "$FRUIT and $VEGGIE are healthy foods"
```

Running this new program produces the following output:

```
ahoover@video> foods2.sh
Name a fruit?
apple pie
Vegetable?
ice cream
cake
apple pie and ice cream cake are healthy foods
ahoover@video>
```

Note that the extra spaces have been preserved.

There are a handful of symbols that affect how output is displayed. As just mentioned, double quotes group multiple words into a single argument, preventing the collapsing of whitespace. The following code demonstrates some other special symbols:

```
#!/bin/sh
# This is a comment
# Special symbols include # $ \ ` { }
HI=Hello
echo HI           # displays HI
echo $HI          # displays Hello
echo \$HI         # displays $HI
echo '$HI'        # displays $HI
echo "$HI"        # displays nothing?
echo "$(HI)J"     # displays HelloJ
```

The # symbol starts a comment, in which everything after it is considered part of the comment. The $ symbol indicates that the rest of the string is the name of a variable. The \ symbol is an escape sequence and indicates that the next character should be displayed literally; this allows for the display of the reserved symbols in output. The use of single quotes (') indicates that everything inside them should be displayed literally including any special symbols. The braces ({}) can be used to enclose the name of a variable when it is to be displayed adjacent to other text; in this manner, the shell knows the extent of the variable name. In the second to last line in the example above, the shell tries to display the value of the variable HIJ, which is undefined and hence displayed as empty.

### 9.2.2 Variables

Variables do not need to be explicitly declared before being used. The first time a new variable name is seen, the shell programming environment allocates space for it automatically. For example:

```
#!/bin/sh
ROCKS=4
echo PRICE?
read PRICE
echo $ROCKS rocks for sale, $PRICE each
```

If this code is stored in a file named rocks.sh, then it can be executed as follows:

```
ahoover@video> rocks.sh
PRICE?
$1.25
4 rocks for sale, $1.25 each
ahoover@video>
```

This can seem quite strange to someone familiar with C programming or other high-level languages. It is one of the shortcuts provided by shell programming. The idea is to save the programmer the time required to write explicit variable declarations, allowing variables to be declared on-the-fly.
