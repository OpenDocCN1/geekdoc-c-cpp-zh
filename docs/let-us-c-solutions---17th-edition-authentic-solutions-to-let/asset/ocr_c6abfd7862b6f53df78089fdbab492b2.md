+   (b) Right click on the project name and select 'Properties' from the menu that pops up. On doing so, a 'Property Pages' dialog box would appear.

+   (c) From the left pane of this dialog box first select 'Configuration Properties' followed by 'C/C++'.

+   (d) In C/C++ options select 'Advanced'.

+   (e) Change the 'Compile As' option to 'Compile as C code (/TC)'.

Once this setting is made you can now compile the program using Ctrl+F5. This time no error would be flagged, and the program would compile and execute successfully.

# Compilation and Execution at Linux Command-line

C programs can be compiled and executed even at command-line, i.e. without using any IDE. Many programmers prefer this mode. In such cases we need to use an editor to type the program and a compiler to compile it. For example, if you wish to compile and execute programs at Linux command prompt, then you may use an editor like vi or Vim and a compiler like GCC. In such as case you need to follow the following steps to compile and execute your program.

+   (a) Type the program and save it under a suitable name, 'hello.c'.

+   (b) At the command prompt switch to the directory containing 'hello.c' using the cd command.

+   (c) Compile the program using GCC compiler as shown below.

```
$ gcc hello.c
```

+   (d) On successful compilation, GCC produces a file named 'a.out'. This file contains the machine language code of the program which can now be executed.

+   (e) Execute the program using the following command:

```
$ ./a.out
```

# CHAPTER O NE

# Getting Started

[A] Which of the following are invalid C constants and why?

[B] Which of the following are invalid variable names and why?

[C] State whether the following statements are True or False:

+   (a) C language has been developed by Dennis Ritchie.

Answer: True

+   (b) Operating systems like Windows, Unix, Linux and Android are written in C.