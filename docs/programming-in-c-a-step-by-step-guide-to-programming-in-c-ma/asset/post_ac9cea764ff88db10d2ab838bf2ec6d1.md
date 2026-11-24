
{
...
}
```

When main is called, argc will be a count of the number of command-line arguments, and argv will be an array ("vector") of the arguments themselves. Since each word is a string which is represented as a pointer-to-char, argv is an array-of-pointers-to-char. Since we are not *defining* the argv array, but merely declaring a parameter which references an array somewhere else (namely, in main's caller, the run-time startup code), we do not have to supply an array dimension for argv. (Actually, since functions never receive arrays as parameters in C, argv can also be thought of as a pointer-to-pointer-to-char, or char **. But multidimensional arrays and pointers to pointers can be confusing, and we haven't covered them, so we'll talk about argv as if it were an array.) (Also, there's nothing magic about the names argc and argv. You can give main's two parameters any names you like, as long as they have the appropriate types. The names argc and argv are traditional.)

The first program to write when playing with argc and argv is one which simply prints its arguments:

### Program 13.3: To illustrate the use of command line arguments
#include <stdio.h>

```
main(int argc, char *argv[])
{
int i;

for(i = 0; i < argc; i++)
printf("arg %d: %s\n", i, argv[i]);
return 0;
}
```

(This program is essentially the Unix or MS-DOS echo command.)

If you run this program, you'll discover that the set of “words” making up the command line includes the command you typed to invoke your program (that is, the name of your program). In other words, argv[0] typically points to the name of your program, and argv[1] is the first argument.

There are no hard-and-fast rules for how a program should interpret its command line. There is one set of conventions for Unix, another for MS-DOS, another for VMS. Typically you’ll loop over the arguments, perhaps treating some as option flags and others as actual arguments (input files, etc.), interpreting or acting on each one. Since each argument is a string, you’ll have to use strcmp or the like to match arguments against any patterns you might be looking for. Remember that argc contains the number of words on the command line, and that argv[0] is the command name, so if argc is 1, there are no arguments to inspect. (You’ll never want to look at argv[i], for i >= argc, because it will be a null or invalid pointer.)

A further example of the use of argc and argv now follows:

### Program 13.4: To illustrate the use of command line arguments

```
void main(int argc, char *argv[])
{
if (argc != 2) {
printf("Specify a password");
exit(1);
}
if (!strcmp(argv[1], "password"))
printf("Access Permitted");
else
{
printf("Access denied");
exit(1);
}
program code here ......
}
```

This program only allows access to its code if the correct password is entered as a command-line argument. There are many uses for command-line arguments and they can be a powerful tool.

As another example, here is a program which copies one or more input files to its standard output. Since “standard output” is usually the screen by default, this is therefore a useful program for displaying files. (It’s analogous to the obscurely-named Unix cat command, and to the MS-DOS type command.)

### Program 13.5: To copy one or more input files to standard output
#include <stdio.h>

```
main(int argc, char *argv[])
{
int i;
FILE *fp;
int c;

for(i = 1; i < argc; i++)
{
fp = fopen(argv[i], "r");
if(fp == NULL)
{
fprintf(stderr, "cat: can't open %s\n", argv[i]); continue;
}
while((c = getc(fp)) != EOF) putchar(c);
fclose(fp);
}
return 0;
}
```

As a historical note, the Unix cat program is so named because it can be used to concatenate two files together, like this:
cat a b > c

This illustrates why it's a good idea to print error messages to stderr, so that they don't get redirected. The “can't open file” message in this example also includes the name of the program as well as the name of the file.

Yet another piece of information which it's usually appropriate to include in error messages is the reason why the operation failed, if known. For operating system problems, such as inability to open a file, a code indicating the error is often stored in the global variable errno. The standard library function strerror will convert an errno value to a human-readable error message string. Therefore, an even more informative error message printout would be

```
fp = fopen(argv[i], "r");
if(fp == NULL)
fprintf(stderr, "cat: can't open %s: %s\n",
argv[i], strerror(errno));
```

If you use code like this, you can #include <errno.h> to get the declaration for errno, and <string.h> to get the declaration for strerror().

Final example program takes two command-line arguments. The first is the name of a file, the second is a character. The program searches the specified file, looking for the character. If the file contains at least one of these characters, it reports this fact. This program uses argv to access the file name and the character for which to search.

### Program 13.6: To search the specified file, looking for the character

```
/*Search specified file for specified character. */
#include <stdio.h>
#include <stdlib.h>
void main(int argc, char *argv[])
{
FILE *fp; /* file pointer */
char ch;

/* see if correct number of command line arguments */ if(argc != 3) {
printf("Usage: find <filename> <ch>\n");
exit(1);
}

/* open file for input */
if ((fp = fopen(argv[1], "r")) == NULL) { printf("Cannot open file \n");
exit(1);
}
/* look for character */
while ((ch = getc(fp)) != EOF) /* where getc() is a */
if (ch == *argv[2]) { /* function to get one char */
printf("%c found", ch); /* from the file */
break;
}
fclose(fp);
}
```

## Self Assessment Questions

- 13. Command line argument is a parameter supplied to a program when the program is invoked. (True/False)
- 14. In the command line arguments of main(), argv is an array-of-pointers-to-________.
- 15. The __________ is a parameter supplied to a program when the program is invoked.

## 13.8 Summary

“Standard input” and “standard output” are two predefined I/O streams which are implicitly available to us. To actually open a file, and receive the “token” which you'll store in your file pointer variable, you call fopen. fopen accepts a file name (as a string) and a mode value indicating among other things whether you intend to read or write this file. The file pointer which keeps track (both for your sake and the library's) of which file you're talking about.

For each of the I/O library functions we've there's a companion function which accepts an additional file pointer argument telling it where to read from or write to. The standard I/O functions maintain two indicators with each open stream to show the end-of-file and error status of the stream. The Random Access functions allow control over the implied read/write position in the file. The command line argument is a parameter supplied to a program when the program is invoked.

## 13.9 Terminal Questions

- 1. The skeletal outline of a C program is shown below: #include <stdio.h>
  main()
  {
  FILE *pt1, *pt2; char name[20];
  pt1 = fopen("sample.old", "r"); pt2 = fopen("sample.new","w"); .........
  fclose(pt1);
  fclose(pt2);
  }
  a) Read the string represented by name from the data file sample.old.
  b) Display it on the screen
  c) Enter the updated string.
  d) Write the new string to the data file sample.new

- 2. What is a command line argument and what is its use? Explain

## 13.10 Answers to Self Assessment Questions

- 1. stdio.h
- 2. true
- 3. File pointer
- 4. True
- 5. false
- 6. three
- 7. True
- 8. clearerr
- 9. ferror
- 10. ftell
- 11. true
- 12. fgetpos
- 13. true
- 14. char
- 15. Command line argument

## 13.11 Answers to Terminal Questions

- 1. a) fscanf(pt1, "%s", name);
  b) printf("Name: %s\n", name);
