
if (fopen( ))
{
    printf ( "TRIAL" );
    fprintf;
}

Now when the error occurs, the error message that is displayed is:

TRIAL: Permission denied

This means we can precede the system error message with any message of our choice. In our program, we have just displayed the filename in place of the error message.

## Standard File Pointers

To perform reading or writing operations on a file, we need to use fopen( ) to set up a file pointer to refer to this file. Most OSs also predefined pointers for three standard files. To access these pointers, we need not use fopen( ). These standard file pointers are shown in Figure 20.1.

| Standard File pointer | Description |
| :--- | :--- |
| stdin | Standard input device (Keyboard) |
| stdout | Standard output device (Monitor) |
| stderr | Standard error device (Monitor) |

Figure 20.1

So if we use the statement ch = fgetc ( stdin ), it would read a character from the keyboard rather than from a file. We can use this statement without any need to use fopen( ) or fclose( ) function calls.

## I/O Redirection

Most operating systems incorporate a powerful feature that allows a program to read from and write to files, even when such a capability has not been incorporated in the program. This is done through a process called 'redirection'.

Normally a C program receives its input from the standard input device, which is assumed to be the keyboard, and sends its output to the standard output device, which is assumed to be the monitor. In other words, the OS makes certain assumptions about where input should come from and where output should go. Redirection permits us to change these assumptions.

For example, using redirection the output of the program that normally goes to the monitor can be sent to the disk or the printer without really making a provision for it in the program. This is often a more convenient and flexible approach than providing a separate function in the program to write to the disk or printer. Similarly, redirection can be used to read information from disk file directly into a program, instead of receiving the input from keyboard.

To use redirection facility we need is to execute the program from the command prompt, inserting the redirection symbols at appropriate places. Let us understand this process with the help of a program.

### Redirecting the Output

Let's see how we can redirect the output of a program, from the screen to a file. We'll start by considering the simple program shown below.

```
* File name: util.c */
#include <stdio.h>
int main( )
{
    char ch ;
    while ( ( ch = getchar( ) ) != EOF )
        fputc ( ch, stdout ) ;
    return 0 ;
}
```

On compiling this program, we would get an executable file UTIL.EXE. Normally, when we execute this file, the `fputc( )` function will cause whatever we type to be printed on screen, until we type Ctrl-Z, at which point the program will terminate, as shown in the following sample run. The Ctrl-Z character is often called end of file character.

```
C>UTIL.EXE
perhaps I had a wicked childhood,
perhaps I had a miserable youth,
but somewhere in my wicked miserable past,
must have been a moment of truth
```

Now let's see what happens when we invoke this program in a different way, using redirection:

```
C> POEM > POEM.TXT
```

Here we are causing the output to be redirected to the file POEM.TXT. Can we prove that this output has indeed gone to the file POEM.TXT? Yes, by opening the file POEM.TXT in any editor. You would see the result of our typing sitting in the file. The redirection operator, '>', causes any output intended for the screen to be written to the file whose name follows the operator.

Note that the data to be redirected to a file doesn't need to be typed by a user at the keyboard; the program itself can generate it. Any output normally sent to the screen can be redirected to a disk file. As an example, consider the following program for generating the ASCII table on screen:

```
* Program to print ASCII table */
#include <stdio.h>
main()
{
    int i;
    for (i=0; i<=255; i++ )
    {
        printf("%c %d \n", i, i);
    }
    return 0;
}
```

When this program is compiled and then executed at command prompt using the redirection operator,

```
C> ASCII.EXE > TABLE.TXT
```

the output is written to the file. This can be a useful capability any time you want to capture the output in a file, rather than displaying it on the screen.

### Redirecting the Input

We can also redirect input to a program so that, instead of reading a character from the keyboard, a program reads it from a file. Let us now see how this can be done.

To redirect the input, we need to have a file containing something to be displayed. Suppose we use a file called NEWPOEM.TXT containing the following lines:

```
Let's start at the very beginning.
A very good place to start!
```

We'll assume that using some text editor these lines have been placed in the file NEWPOEM.TXT. Now, we use the input redirection operator '<' before the file, as shown below.

```
C> type < NEWPOEM.TXT
Let's start at the very beginning.
A very good place to start!
```

The lines are printed on the screen with no further effort on our part.

### Both Ways at Once

Redirection of input and output can be done together; the input for a program can come from a file via redirection, at the same time its output can be redirected to a file. Such a program is called a filter. The following command demonstrates this process:

```
C> UTIL.EXE < NEWPOEM.TXT > POETRY.TXT
```

In this case, our program receives the redirected input from the file NEWPOEM.TXT and instead of sending the output to the screen, it redirects it to the file POETRY.TXT.

While using such multiple redirections, don't try to send output to the same file from which you are receiving input. This is because the output file is erased before it is written to. So by the time we manage to receive the input from a file, it is already erased.

Redirection can be a powerful tool for developing utility programs to examine or alter data in files. Another OS operator can be used to relate two programs directly, so that the output of one is fed directly into another, with no files involved. This is called ‘piping’, and is done using the operator ‘|’, called pipe. We won’t pursue this topic, but you can read about it in the OS Help.

## Exercises

### [A] Answer the following

### (a) How will you use the following program to:

- Copy the contents of one file into another.
- Create a new file and add some text to it.
- Display the contents of an existing file.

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

### (b) State True or False:

- 1. We can send arguments at command line even if we define **main( )** function without parameters.
- 2. To use standard file pointers we don’t need to open the file using **fopen( )** .
- 3. The zeroth element of the **argv** array is always the name of the executable file.

### (c) Write a program using command line arguments to search for a word in a file and replace it with the specified word. The usage of the program is shown below.

```
C> change <old word> <new word> <filename>
```

### (d) Write a program that can be used at command prompt as a calculating utility. The usage of the program is shown below.

```
C> calc <switch> <n> <m>
```

Where, **n** and **m** are two integer operands. **switch** can be any arithmetic operator. The output should be the result of the operation.

- C>, # are called command prompts in Windows and Linux respectively
- Command-line arguments are arguments provided to main( ) from command-line
- Command-line args are collected in main( ) in variables argc and argv
  - argc - Count of arguments
  - argv - Vector (array) of arguments
  - Any variable names other than argc, argv are ok
- char *argv[] is an array of pointers to strings. So all arguments are received as strings and their addresses are stored in argv[]
- Errors in reading / writing from / to a file can be detected using ferror( ) and reported using perror( ) :
  - ch = fgetc ( fp ) ;
  - if ( ferror( ) )
  - perror ( "ERROR while reading" ) ;
- Most OSs predefine pointers for three standard files :
  - stdin - standard input device (keyboard)
  - stdout - standard output device - monitor
  - stderr - standard error device - monitor
- To use and give up these pointers, we need not use fopen( ) and fclose( )
- The statement ch = fgetc ( stdin ) would read a character from the keyboard
- If a program uses stdin then using < at command prompt input can be redirected to be received from a file
- If a program uses stdout and stderr then using > at command prompt output and error messages can be redirected to a file
- The operators < and > are called redirection operators
