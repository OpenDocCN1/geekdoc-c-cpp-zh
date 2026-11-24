# ## 2. Compiling and Running Your First Program

In this chapter, you are introduced to the C language so that you can see what programming in C is all about. What better way to gain an appreciation for this language than by taking a look at an actual program written in C?

This chapter is short, but you'll be surprised at how much ground you can cover in a brief chapter, including

+   - Writing your first program.
+   - Modifying it to change its output.
+   - Understanding the main() function.
+   - Outputting information with the printf() function
+   - Improving your program's readability with comments

To begin with, you'll choose a rather simple example—a program that displays the phrase “Programming is fun.” in your window. Program 2.1 shows a C program to accomplish this task.

Program 2.1 Writing Your First C Program

Click here to view code image

```
#include <stdio.h>

int main (void)
{
    printf ("Programming is fun.\n") ;
    return 0;
}
```

In the C programming language, lowercase and uppercase letters are distinct. In addition, in C, it does not matter where on the line you begin typing—you can begin typing your statement at any position on the line. This fact can be used to your advantage in developing programs that are easier to read. Tab characters are often used by programmers as a convenient way to indent lines.

# ## Compiling Your Program

Returning to your first C program, you first need to type it into a file. Any text editor can be used for this purpose. Unix users often use an editor such as vi or emacs.

C compilers recognize filenames that end in the two characters “.” and “c” as C