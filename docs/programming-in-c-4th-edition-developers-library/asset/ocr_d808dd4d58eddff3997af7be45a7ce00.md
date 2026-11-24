# 14. Working with Larger Programs

The programs that have been illustrated throughout this book have all been very small and relatively simple. Unfortunately, the programs that you will have to develop to solve your particular problems will probably be neither as small nor as simple. Learning the proper techniques for dealing with such programs is the topic of this chapter. As you will see, C provides all the features necessary for the efficient development of large programs. In addition, developing with an Integrated Development Environment (IDE) or using one of several utility programs—which are briefly mentioned in this chapter—can make working with large projects easier.

This chapter covers a number of topics that are specific to whichever operating system and development environment you use, but the concepts are good to learn in case you find yourself using different development environments. Some of the topics covered include:

+   - Breaking larger programs into multiple files
+   - Compiling several files into one executable
+   - Working with external variables
+   - Extending the use of header files
+   - Improving your programs with utilities

# Dividing Your Program into Multiple Files

In every program that you've seen so far, it was assumed that the entire program was entered into a single file—presumably via some text editor that came with your C compiler, or a stand-alone product such as `emacs`, `vim`, or some Windows-based editor—and then compiled and executed. In this single file, all the functions that the program used were included—except, of course, for the system functions, such as `printf()` and `scanf()`. Standard header files such as `<stdio.h>` and `<stdbool.h>` were also included for definitions and function declarations. This approach works fine when dealing with small programs—that is, programs that contain up to 100 statements or so. However, when you start dealing with larger programs, this approach no longer suffices. As the number of statements in the program increases, so does the time it takes to edit the program and to subsequently recompile it. Not only that, large programming applications frequently require the efforts of more than one programmer. Having everyone work on the same source file, or even on their own copy of the same source file, is unmanageable.

C supports the notion of modular programming in that it does not require that all the statements for a particular program be contained in a single file. This means that you can enter your code for a particular module into one file, for another