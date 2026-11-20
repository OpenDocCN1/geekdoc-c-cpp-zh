# Dust Off That Compiler

After you have everything installed, you need to confirm that your compiler works. The easiest way to do that is to write a C program. Since you should already know at least one programming language, I believe you can start with a small but extensive example.

```
#include <stdio.h>

/* This is a comment. */
int main(int argc, char *argv[])
{
    int distance = 100;

    // this is also a comment
    printf("You are %d miles away.\n", distance);

    return 0;
}
```

If you have problems getting the code up and running, watch the video for this exercise to see me do it first.

# Breaking It Down

There are a few features of the C language in this code that you might or might not have figured out while you were typing it. I'll break this down, line by line, quickly, and then we can do exercises to understand each part better. Don't worry if you don't understand everything in this breakdown. I am simply giving you a quick dive into C and promise you will learn all of these concepts later in the book.

Here's a line-by-line description of the code:

+   - ex1.c1 An #include, and it is the way to import the contents of one file into this source file. C has a convention of using .h extensions for header files, which contain lists of functions to use in your program.
+   - ex1.c3 This is a multiline comment, and you could put as many lines of text between the opening /* and closing */ characters as you want.
+   - ex1.c4 A more complex version of the main function you've been using so far. How C programs work is that the operating system loads your program, and then it runs the function