In Chapters 18 and 19 we saw how Console I/O and File I/O operations are done in C. There are still some more issues related with input/output that remain to be understood. These issues help in making the I/O operations more elegant.

# Using argc and argv

While executing the file-copy program in Chapter 19, we are prompted to enter the source and target filenames. Instead of the program prompting us to enter these filenames, we should be able to supply them at command prompt, in the form:

```
filecopy PR1.C PR2.C
```

where, 'filecopy' is the executable form of our C program, 'PR1.C' is the source filename and 'PR2.C' is the target filename. The command prompt is C:\> if you are using command window. Search box if you are using Windows 10 and $ prompt if you are using Linux.

This improvement is possible by passing the source filename and target filename to the function main( ). This is illustrated in the program given below.

```
# include <stdio.h>
# include <stdlib.h>
int main ( int argc, char *argv[] )
{
    FILE *fs, *ft;
    char ch;
    if ( argc != 3 )
    {
        puts ( 'Improper number of arguments\n' ) ;
        exit ( 1 ) ;
    }
    fs = fopen ( argv[ 1 ], "r" ) ;
    if ( fs == NULL )
    {
        puts ( "Cannot open source file\n" ) ;
        exit ( 2 ) ;
    }
    ft = fopen ( argv[ 2 ], "w" ) ;
    if ( ft == NULL )
    {
```