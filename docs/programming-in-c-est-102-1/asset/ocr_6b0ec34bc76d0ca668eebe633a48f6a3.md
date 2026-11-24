```
return 0;
}
```

OUTPUT

```
Welcome to department of ECE
```

# 5.2.2.3 Writing to a file

To write the file, we must open the file in a mode that supports writing. For example, if you open a file in "r" mode, you won't be able to write the file as "r" is read only mode that only allows reading.

In C, when you write to a file, newline characters "\n' must be explicitly added.

**The stdio library offers the necessary functions to write to a file:**

+   a) fputc(char, file_pointer): It writes a character to the file pointed to by file_pointer.

The syntax is :

```
int fputc(int c, FILE *stream)
```

Example 27:

```
#include <stdio.h>
int main()
{
FILE *fp;
fp = fopen("ece1.txt", "w");//opening file
fputc('J',fp);//writing single character into file
return 0;
}
```

OUTPUT

```
Will create a ece1.txt file in same folder as the program and it will have the content a single character J.
```

+   b) fputs(str, file_pointer): It writes a string to the file pointed to by file_pointer.

The syntax is :

```
int fputs(const char *s, FILE *stream)
```

Example 28:

```
#include <stdio.h>
int main()
{
FILE *fp;
```