# # Choosing a Build System

A bad reason for choosing a build system is to avoid learning how to build projects from the command line. The command line should always be your first build system to consider. If your project can easily be compiled from the command line then anyone can easily drag your source files into their favourite build system too, which means your code is easy to distribute.

+   1. Compile directly from the command line.
+   2. When your command gets quite long write it into a shell or batch script.
+   3. When it gets more complex consider a Makefile.
+   4. If you are widely distributing complex code projects for multiple platforms and development environments then consider a meta-build system.
+   5. Put work into simplifying the build requirements of your project.

The following sections review building programs from the command line with GCC, then we will move those examples into a Makefile. Other compilers use almost the same instructions, with slightly different flags and options.

# # Linking a C Program with Multiple Source Files

To create a program from more than one source file you simply add those into the compilation command

```
gcc main.c second.c
```

+   - One file, and only one file, must contain a function called main().
+   - Symbols (variable and function names) are considered external by default during linking, which means they can be shared between files.
+   - But source files are compiled without knowing about any other files.
+   - To call a function in main.c that is defined in second.c you need to add a declaration of that function at the top of main.c. The compiler then trusts