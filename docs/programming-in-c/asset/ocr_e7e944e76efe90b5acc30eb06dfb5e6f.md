# Result of program
Same as Example E16x1

A binary file is opened in the write mode, and digits from 0 to 19 are written on to the file. The file is then closed using fclose. The same file is opened in the append mode again, and numbers from 20 to 99 are appended to the file. After the file is closed, the file is opened in the read mode. The contents of the file are read using scanf and written to the monitor. Remember to leave a space before %d in fprintf, as otherwise we may have a problem. The file is closed again. We have used the same file pointer, since at any time only one file is in use. If more than one file is to be kept open simultaneously, it may call for multiple pointers.

# EXERCISE

Rewrite the program given in example E16x1 and E16x2 with files opened in the text mode.

# READING CHARACTERS FROM A FILE

After having worked with formatted I/O, let us now look at unformatted I/O. If we want to read a character from the file, we can use the getc() or fgetc() functions. If alpha is the name of the character variable, we can write

```
alpha = fgetc (fp);
```

This means the character pointed to by fp is read and assigned to alpha. A summary of header files and functions are given in Annex 3. We can also go to the help screen of the “C” language system to get more details, as well as search for help on any of the library functions. The help screen gives the syntax of the functions, and also provides examples in which the function or command is used. Even after reading this book or any other book on “C” we will not be able to use all the functions. Hence the best way is to take the help from help screen whenever other functions are to be used.

Now fgetc() reads the character pointed to by fp. It then increments fp so that fp points to the next character. We can keep on incrementing fp till the end of file i.e., end of data is reached. When a file is created in the text mode the system inserts a special character at the end of the text. Therefore while reading a file, when the last character has been read and the end of the file is reached, EOF is returned by the file pointer. The following program reads one character at a time till EOF is reached, from an already created text file, ss.doc. The program is implemented using do...while statement.

```
/* Example E16x3 - reading characters from a file */
#include <stdio.h>
int main()
{
    int alpha;
    FILE *Fp;
    fp=fopen("ss.doc", "r");
    do
    {
        alpha=fgetc(fp);
```