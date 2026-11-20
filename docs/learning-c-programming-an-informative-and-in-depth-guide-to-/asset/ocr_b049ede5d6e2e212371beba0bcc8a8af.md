```
#ifndef
#ifndef WINDOWS
#warning
#warning Non-critical error found
#error
#error Windows is an unsupported platform
```

The '#' and the guideline name can't be derived from a macro expansion. For example, if the word 'foo' is specified as a macro that expands to the word 'define', this does not imply that the preprocessing directive '#foo' is legal.

A developer writes a C program, and the program checks to see whether any preprocessor directives are accessible before continuing. The act event of the preprocessor will be performed if it is available; otherwise, the compiler will build the object code. The linker will next carry out the instructions in the code. If no preprocessor commands are provided, the program will be passed to the compiler. The compiler will generate the object code, and the linker will execute the code after that.

# 7.3: Headers files

A header file is a file that encompasses C directives and macro definitions that are shared amongst various source files. When you use the C preprocessor directive '#include' in your program, you request that a header file be included in your program. The inheritance includes one main program in that other header file (or vice versa).

Header files are supporting files for your C program that include definitions of different functions and their related variables, which must be exported into your C program with the assistance of the preprocessor #include a command for your C program to operate properly. All header files have the extension '.h,' which includes C function declarations and macro definitions. The header files may be requested by