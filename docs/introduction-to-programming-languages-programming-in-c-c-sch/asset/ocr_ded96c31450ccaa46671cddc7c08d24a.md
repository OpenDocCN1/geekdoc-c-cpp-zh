# B.5 Programming environments supporting Prolog programming

In this section, we will explain how to use the GNU Prolog environment under the Unix operating system to edit, compile, and execute Prolog programs. A short introduction to Unix and basic Unix commands is given in Appendix B.1.

# B.5.1 Getting started with the GNU Prolog environment

After you have logged onto a Unix server with GNU Prolog installed, you can create a new directory using the command:

```
mkdir Prologfiles
```

Then you can put all your Prolog files and programs in this directory. You may create subdirectories in this directory.

Enter the directory by using the Change Directory command:

```
cd Prologfiles
```

To write a GNU Prolog program, you can either use a Unix editor, for example, pico or vi (pico is more convenient) or upload (e.g., using an FTP client software) a pre-edited file into the directory Prologfiles. The name of a Prolog program should have an extension .pl.

To compile a Prolog program, say myprologprog.pl, type the command

```
host> gplc myprologprog.pl
```

at the operating system prompt host>, where gplc is the GNU Prolog compiler.

The compiler will generate the machine code program, sometimes called executable, stored under the name myprologprog.

Then you can start GNU Prolog by typing gprolog at the operating system prompt host>

```
host> gprolog
```

Before you write a program of your own, you can execute the Prolog built-in functions in the GNU Prolog environment

```
| ?- write(hello). % hello is a constant
| ?- write(Hello). % Hello is a variable. Its address will be displayed'
| ?- write('hello world'). % a string is printed
| ?- read(Y), write('The variable entered is '), write(Y), nl.
% nl prints a newline. Type a period and an enter at the end of the input
| ?- X is 2+2.
| ?- Y is 5*8.
| ?- Y is 2*+10.
| ?- 2*2 =:= 2+2. % returns yes.
| ?- =:=(2*2, 2+2). % returns yes.
```