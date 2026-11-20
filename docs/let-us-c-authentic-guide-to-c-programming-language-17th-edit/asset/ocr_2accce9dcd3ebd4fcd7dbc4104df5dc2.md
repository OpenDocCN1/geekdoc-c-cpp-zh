Often data is so large that all of it cannot be stored in memory and only a limited amount of it can be displayed on the screen. Also, memory is volatile and its contents would be lost once the program is terminated. At such times, it becomes necessary to store the data in a 'file' on disk so that it can be later retrieved, used and displayed either in part or in whole. This chapter discusses how file I/O operations can be performed.

# File Operations

There are different operations that can be carried out on a file. These are:

+   (a) Creation of a new file
+   (b) Opening an existing file
+   (c) Reading from a file
+   (d) Writing to a file
+   (e) Moving to a specific location in a file (seeking)
+   (f) Closing a file

Let us write a program to read a file and display its contents on the screen. We will first list the program and show what it does, and then dissect it line-by-line. Here is the listing...

```
/* Display contents of a file on screen. */
#include <stdio.h>
main()
{
FILE *fp;
char ch;
fp = fopen("POEM.TXT", "r");
while (1)
{
ch = fgetc(fp);
if (ch == EOF)
break;
printf("%c", ch);
}
fclose(fp);
return 0;
}
```