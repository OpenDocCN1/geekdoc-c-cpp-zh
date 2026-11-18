![](bbox=[0.25, 0.08, 0.75, 0.24])

Up to now, we have looked at some simple programs that take values which have been set in the source code, manipulated these values and printed the results of these manipulations. You have to agree that while what we have learned so far is important, it is rather limited. In order to write any particularly useful programs, the programmer would need to know all the values the program needs in advance. This is hardly ever the case, and it is far better from the user's point of view if the program can receive values at the time it is run, rather than the time it is compiled.

Never fear! This chapter will teach you the basics of how the user can provide data to your programs to make them more flexible. This data can be provided in two ways – either passively, at the time the program is first executed (via what are known as command line arguments or CLAs for short) or interactively while the program is already running. You will learn some important differences between these two methods, and how to choose between them for a given situation.

By the end of this chapter, you should be able to differentiate between the two sorts of input (command line argument and interactive), understand how both forms of input can be used in your programs, and determine which form to use for which purpose.

![](bbox=[0.25, 0.6, 0.75, 0.76])

Virtually every program you will ever run from a command line, via a terminal on a Unix system, or via a DOS or Command Prompt on a Windows system, can be made to perform its task slightly differently depending on how it is invoked. Nowadays the command line is often hidden from us behind a “point-and-click” interface, so here’s a reminder of what it’s all about.

Users give instructions to computers as commands, words that have special meanings. These commands are interpreted by the operating system, which causes the computer to do something useful by executing a program. Usually,