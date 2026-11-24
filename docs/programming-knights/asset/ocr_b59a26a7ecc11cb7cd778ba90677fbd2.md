When we compile this program and run the executable, the following prints out to the screen:

```
I love C programming!!!
```

Now, let's break this program down into its different components, briefly analyzing each one. We will only give cursor y explanations here, adding detail later in the book when we look at more difficult programs. Although it's frustrating, it's easier to accept certain features of the C language without fully understanding them as you first learn. Then, as you learn more features, better explanations can be given about why the features you currently use work the way they do.

# Comments

The first three lines of this program are part of the header comment. One way to denote a comment is to put two forward slashes without a space together. All subsequent characters on that line are part of the comment. Here are the comments from our program:

```
// Arup Guha
// 1/22/2010
// My Very First C Program!
```

Although the compiler ignores all comments, comments serve to inform the person reading the file about the program it contains. In particular, a header comment informs the reader about who wrote the program, when she wrote it, and gives a brief description of what the program does. Depending on whether the program is written for a class or a company, other general information about it might be included in the header comment.

When we look at longer programs, we'll see comments scattered throughout the entire program, not just at the top of the file.

# Preprocessor directives

The following preprocessor directive will be included in nearly all of our programs:

```
#include <stdio.h>
```

Simply put, a preprocessor directive occurs before a program is compiled. A #include is a specific type of preprocessor directive that allows the programmer to use pre-written C functions that are stored in libraries that come with a standard C compiler. Different libraries have different names and stdio.h is the name of the standard input/output library. (All libraries have header files which always end in .h.) Including stdio.h allows us to use the functions printf and scanf which will be discussed shortly.