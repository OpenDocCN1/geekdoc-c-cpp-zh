# Summary

+   (a) We can pass parameters to a program at command line using the concept of ‘command-line arguments’.
+   (b) The command line argument argv contains values passed to the program, whereas, argc contains number of arguments.
+   (c) We can use the standard file pointer stdin to take input from standard input device, such as keyboard.
+   (d) We can use the standard file pointer stdout to send output to the standard output device, such as a monitor.
+   (e) Redirection allows a program to read from or write to files at command prompt.
+   (f) The operators < and > are called redirection operators.

# Exercise

[A] Answer the following:

(a) How will you use the following program to:

+   - Copy the contents of one file into another.
+   - Create a new file and add some text to it.
+   - Display the contents of an existing file.

```
# include <stdio.h>
int main( )
{
    char ch, str[ 10 ] ;
    while ( ( ch = getc ( stdin ) ) != -1 )
        putc ( ch, stdout ) ;
    return 0 ;
}
```

(b) State True or False:

+   1. We can send arguments at command line even if we define main( ) function without parameters.
+   2. To use standard file pointers we don’t need to open the file using fopen( ).
+   3. The zeroth element of the argv array is always the name of the executable file.