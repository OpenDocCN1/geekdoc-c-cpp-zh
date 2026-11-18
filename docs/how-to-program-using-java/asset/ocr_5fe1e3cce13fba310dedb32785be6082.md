different computer systems. On a Microsoft Windows system, for example, it is normally enough to double-click the mouse on the executable's icon or the development environment may run the program automatically.

In all cases, though, running a program requires the use of the Java Virtual Machine. This is another program that runs the compiled version (the bytecode) of the program on the computer. One of the key advantages of Java is its portability; the compiled version of a program will run with any JVM, running on any sort of computer system.

On the Unix system used for this book the command to execute the program is simply java, so to execute the code contained in the file MyProg.class, the command is:

```
telnet% java MyProg
```

It's time to consult the Local Guide to check how to do it on your system.

# Other useful things

When working on a program it is often very useful to be able to print your source code out. This gives you something that you can scribble all over as you try and work out why your program isn't working as you hope and expect.6 You'll have to consult the Local Guide to find out how to print your programs and to find out where the printers are.

There may be other tools available to help you as you learn to program. There may be a special program called a debugger; this is a tool that lets you step through a program a line at a time to help you find and correct problems. There may be a program that helps you format your source code neatly. Find out what's available and make sure you can use it.

# A closer look

The description of compilation in this chapter is a little simplistic and it will help if you have a slightly better knowledge of what's actually going on when you compile a program. A full discussion of how compilers work is way beyond the scope of this book, and is actually way more than most programmers need to know, but a little more detail will help you when you start looking for errors in your programs.

You have seen that there is an intermediate stage between the source code and the executable version of the program. This stage is called bytecode; it is the first thing created by the compiler from your source code. You will be able to see the files produced by this first stage of the process; the extension they have is always .class.

The bytecode is then executed (by another program called the JVM) which can access other program code from various libraries on the system, known as packages. These packages contain the code needed for the basic Java functions (so that the program knows how to display characters on the screen, for example). All the code, both from your program and from any packages used, is loaded together when the executable is run.