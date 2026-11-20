another, with no files involved. This is called ‘piping’, and is done using the operator ‘|’, called pipe. We won’t pursue this topic, but you can read about it in the OS Help.

# Exercises

# [A] Answer the following

# (a) How will you use the following program to:

+   - Copy the contents of one file into another.
+   - Create a new file and add some text to it.
+   - Display the contents of an existing file.

```
# include <stdio.h>
int main( )
{
    char ch, str[ 10 ] ;
    while ( ( ch = fgetc ( stdin ) ) != -1 )
        fputc ( ch, stdout ) ;
    return 0 ;
}
```

# (b) State True or False:

+   1. We can send arguments at command line even if we define **main( )** function without parameters.
+   2. To use standard file pointers we don’t need to open the file using **fopen( )** .
+   3. The zeroth element of the **argv** array is always the name of the executable file.

# (c) Write a program using command line arguments to search for a word in a file and replace it with the specified word. The usage of the program is shown below.

```
C> change <old word> <new word> <filename>
```

# (d) Write a program that can be used at command prompt as a calculating utility. The usage of the program is shown below.

```
C> calc <switch> <n> <m>
```

Where, **n** and **m** are two integer operands. **switch** can be any arithmetic operator. The output should be the result of the operation.