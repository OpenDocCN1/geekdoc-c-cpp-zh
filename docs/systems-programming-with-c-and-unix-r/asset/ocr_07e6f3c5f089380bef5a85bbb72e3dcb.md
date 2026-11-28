```
struct _IO_FILE {
  int _flags;
  int _fileno;
  int _blksize;
  /* ... many additional fields not printed here ... */
}
```

```
typedef struct _IO_FILE FILE;
```

This code defines a structure that contains information about accessing a file. The code then defines an alias for that structure to simplify writing code. These lines of code explain the commonly seen:

```
#include <stdio.h>

FILE *fpt;
```

First, without including the stdio.h header file, the compiler will not understand the keyword "FILE". Second, by tracing through the definition, we find that the variable fpt is nothing more than a pointer to a structure. When using a library, it is common to use of seemingly exotic and unknown data types. However, they are nothing more than typedefs, aliases, and structure definitions, written out within the header file, to make code more readable and portable.

Header files for the C standard libraries are usually stored in /usr/include on a Unix system. On an MS Windows system, the storage location depends on which compiler is being used. Different compilers store the header files in different locations. The MS Visual C Compiler typically places those header files in C:\Program Files\Microsoft Visual Studio\VC98\Include. It does not particularly matter where header files are placed, as long as the compiler knows where to find them. By default, a compiler will look in its preferred location(s), defined during installation. If a header file is placed in a different location, for example, by installing a new library in a nonstandard location, then the compiler must be told where to find the header file. Using the gcc compiler, this is accomplished by using the -Ipath command line argument. For example:

```
gcc -o sq sq.c -I/usr/include/mathlib -lm
```

The option -I/usr/include/mathlib tells the compiler to look in the /usr/include/mathlib directory, in addition to the standard locations, for any requested include files. We will see this again when we look at the X library.