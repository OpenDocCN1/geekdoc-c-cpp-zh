then tell the C compiler to recompile your modules after the correction has been made:

+   1. The error might be due to a problem with a header file included by that module, for example, which means the header file and not the module would have to be edited.

Click here to view code image

```
$ gcc mod1.c mod2.c main.c -o dbtest
$
```

Because no error message was reported, the executable was placed in the file dbtest.

Normally, the compiler generates intermediate object files for each source file that it compiles. The compiler places the resulting object code from compiling mod1.c into the file mod1.o by default. (Most Windows compilers work similarly, only they might place the resulting object code into .obj files instead of .o files.) Typically, these intermediate object files are automatically deleted after the compilation process ends. Some C compilers (and, historically, the standard Unix C compiler) keep these object files around and do not delete them when you compile more than one file at a time. This fact can be used to your advantage for recompiling a program after making a change to only one or several of your modules. So in the previous example, because mod1.c and main.c had no compiler errors, the corresponding .o files—mod1.o and main.o—would still be around after the gcc command completed. Replacing the c from the filename mod.c with an o tells the C compiler to use the object file that was produced the last time mod.c was compiled. So, the following command line could be used with a compiler (in this case, cc) that does not delete the object code files:

Click here to view code image

```
$ cc mod1.o mod2.c main.o -o dbtest
```

So, not only do you not have to reedit mod1.c and main.c if no errors are discovered by the compiler, but you also don't have to recompile them.

If your compiler automatically deletes the intermediate .o files, you can still take advantage of performing incremental compilations by compiling each module separately and using the -c command-line option. This option tells the compiler not to link your file (that is, not to try to produce an executable) and to retain the intermediate object file that it creates. So, typing

```
$ gcc -c mod2.c
```

compiles the file mod2.c, placing the resulting executable in the file mod2.o.

So, in general, you can use the following sequence to compile your three-module program dbtest using the incremental compilation technique: