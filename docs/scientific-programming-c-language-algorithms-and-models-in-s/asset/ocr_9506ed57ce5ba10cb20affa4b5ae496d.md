parameter and compiles it: gcc acts as an interface for the preprocessor, the compiler and the linker. Strictly speaking, the preprocessor is invoked by the cpp command, while the linker with the ld command.

In summary, in the simplest of cases, the preprocessor writes the program with an editor and assigns a name to the file. By convention, the name of the file, always ends with .c and should always be related to its contents. Once it is saved to disk, the file can be compiled with a command like:

```
gcc -o programme.exe programme.c
```

where programme is the name selected for the application. To load the compiled program into the memory and execute it, it is enough to invoke the command corresponding to the name of the executable file, preceded, if needed, by the path. In Linux, the path corresponding to the current working directory is indicated by a period [symbol]. The filename is separated form the path by a slash:

```
./programme.exe
```

In this way the program is executed and possible messages appear on screen.

# Hands on 2.2 - Using the compiler in the Linux operating system

![](bbox=[0.1, 0.56, 0.25, 0.62])

Copy the text of the Listing 3.8 in a file and name it program.c. To this purpose, use the emacs or nedit editor. For the time being it is not important to understand its contents. Just copy character by character (pay attention not to forget any as the expressions may become invalid!). Invoke the following command

```
cpp program.c
```

A long series of C statements, among which also the ones contained in the file program.c will appear on the screen. Indeed, the preprocessor executes the directives and directs the result to the standard output (stdout), i.e., the predefined output peripheral, which is usually the screen. In particular, note what happens to the symbol G and the characters enclosed between /* and */. The gcc compiler always assumes that the input file first needs to be passed on to the preprocessor (an already preprocessed file will remain invariant under this action). Therefore, a command like

```
gcc program.c
```

automatically calls the preprocessor, who in turn sends its output as an input to the compiler. In turn, this invokes the linker which completes the