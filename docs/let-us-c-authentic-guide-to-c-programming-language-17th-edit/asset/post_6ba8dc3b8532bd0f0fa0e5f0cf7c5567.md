
int, float - no functions
string - fgets(), fputs()

- I/O is always done using a buffer of suitable size
- High level file I/O functions manage the buffer themselves
- While using Low level file I/O functions we have to manage the buffer

- Functions to open and close a file :
  - High level - fopen(), fclose()
  - Low level - open(), close()

- `FILE *fp = fopen ( "temp.dat", "r" ) ;`
- FILE is a structure declared in stdio.h
- fopen() - Creates buffer, Creates structure
- - Returns address of structure and assigns to fp

- `ch = fgetc ( fp ) ;` - Reads char, Shifts pointer to next char
- Returns ASCII value of character read
- Returns EOF if no character is left for reading

- To read a file character by character till we do not reach the end :
  ```
  while ( ( ch = fgetc ( fp ) ) != EOF)
  ```

- To read a file line by line till we do not reach the end :
  ```
  char str[ 80 ] ;
  while ( fgets ( fp, str, 79 ) != NULL )
  ```

- EOF and NULL are macros defined in stdio.h
  ```
  #define EOF -1
  #define NULL 0
  ```

- fopen() :
  - To open file for reading in text mode - "rt" or "r"
  - To open file for writing in text mode - "wt" or "w"
  - To open file for reading in binary mode - "rb"
  - To open file for writing in binary mode - "wb"

- Difference :
  - `fs = fopen ( s, "r" ) ;` - Returns NULL if file is absent

Returns address of FILE structure, if present
- `ft = fopen ( t, "w" ) ;` - Creates new file if file is absent
- Overwrites file, if present
- `fclose ( fs ) ;` - Vacates the buffer
- `fclose ( ft ) ;` - Writes buffer to disk, vacates the buffer

- To read / write record to a file in text mode :
  ```
  struct emp e = { "Ajay", 24, 4500.50 } ;
  fprintf ( fp, "%s %d %f\n", e.name, e.age, e.sal ) ;
  while ( fscanf ( fp, "%s %d %f\n", e.name, &e.age, &e.sal ) != EOF )
  ```

- To read / write record to a file in binary mode :
  ```
  struct emp e = { "Ajay", 24, 4500.50 } ;
  fwrite ( &e, sizeof ( e ), 1, fp ) ;
  while ( fread ( &e, sizeof ( e ), 1, fp ) != EOF )
  ```

- To move the pointer in a file :
  ```
  fseek ( fp, 512L, SEEK_SET ) ;
  ```
  Moves the pointer 512 bytes from the beginning of file

- Other macros :
  - SEEK_END - from end of file
  - SEEK_CUR - from the current position of the pointer

- To read / write a buffer of 512 characters using low level file IO functions :
  ```
  int in, out ; char buffer[ 512 ] ;
  out = open ( "trial.dat", O_WRONLY | O_BINARY | O_CREAT ) ;
  in = open ( "sample.dat", O_RDONLY | O_BINARY ) ;
  write ( out, buffer, 512 ) ;
  n = read ( in, buffer, 512 ) ; /* n - no. of bytes read successfully */
  ```

- Include three files while doing low level file IO :
  ```
  #include <fcntl.h>
  #include <sys/stat.h>
  #include <sys/types.h>
  ```

## 20 More Issues In Input / Output

![](img/b89c7894022dcee44acd869c71d258b6_367_0.png)

> More the merrier...

Ever wondered how some programs are able to receive input at command-line itself? And how they are able to redirect their input and output with ease? Well, nothing great, that is, once you have gone through this chapter...

## Contents

- Using argc and argv
- Detecting Errors in Reading/Writing
- Standard File Pointers
- I/O Redirection
  - Redirecting the Output
  - Redirecting the Input
  - Both Ways at Once
- Exercises
- KanNotes

In Chapters 18 and 19 we saw how Console I/O and File I/O operations are done in C. There are still some more issues related with input/output that remain to be understood. These issues help in making the I/O operations more elegant.

### Using argc and argv

While executing the file-copy program in Chapter 18, we are prompted to enter the source and target filenames. Instead of the program prompting us to enter these filenames, we must be able to supply them at command prompt, in the form:

filecopy PR1.C PR2.C

where, ‘filecopy’ is the executable form of our C program, ‘PR1.C’ is the source filename and ‘PR2.C’ is the target filename. The command prompt is C:\> if you are using command window, Windows if you are using Windows and $ prompt if you are using Linux.

This improvement is possible by passing the source filename and target filename to the function main(). This is illustrated in the program given below.

```
#include <stdio.h>
#include <conio.h>
int main(int argc, char *argv[])
{
    FILE *fs, *ft;
    char ch;
    if (argc != 3)
    {
        puts("Improper number of arguments\n");
        exit(0);
    }
    fs = fopen(argv[1], "r");
    if (fs == NULL)
    {
        puts("Cannot open source file\n");
        exit(2);
    }
    ft = fopen(argv[2], "w");
    if (ft == NULL)
    {
        puts("Cannot open target file\n");
    }
    while (1)
    {
        ch = fgetc(fs);
        if (ch == EOF)
            break;
        else
            fputc(ch, ft);
    }
    fclose(fs);
    fclose(ft);
    return 0;
}
```

The arguments that we pass on to main( ) at the command prompt are called command-line arguments. The function main( ) can have two arguments, traditionally named as argc and argv. Out of these, argv is an array of pointers to strings and argc is an int whose value is equal to the number of strings to which argv points.

When the program is executed, the strings on the command line are passed to main( ). More precisely, the strings at the command line are stored in memory and address of the first string is stored in argv[ 0 ], address of the second string is stored in argv[ 1 ] and so on. The argument argc is set to the number of strings given at the command line. For example, in our sample program, if at the command prompt we give,

```
mcopy PR1.C PR2.C
```

then,

```
argc would contain 3
argv[ 0 ] would contain base address of the string 'filecopy'
argv[ 1 ] would contain base address of the string 'PR1.C'
argv[ 2 ] would contain base address of the string 'PR2.C'
```

Whenever we pass arguments to main( ), it is a good habit to check whether the correct number of arguments have been passed to main( ) or not. In our program this has been done through,

```
if ( argc != 3 )
    {
        printf ( "Command line argument error!\n" );
        exit ( 1 );
    }
```

Rest of the program is same as the earlier file-copy program.

One final comment... the while loop that we have used in our program can be written in a more compact form, as shown below.

```
while ( ( ch = fgetc ( fs ) ) != EOF )
    {
        fputc ( ch, ft );
    }
```

This avoids the usage of an indefinite loop and a break statement to come out of this loop. Here, first fgetc ( fs ) gets the character from the file, assigns it to the variable ch, and then ch is compared against EOF. Remember that it is necessary to put the expression

```
ch = fgetc ( fs )
```

within a pair of parentheses, so that first the character read is assigned to variable ch and then it is compared with EOF.

There is one more way of writing the while loop. It is shown below.

```
while ( !feof ( fs ) )
    {
        ch = fgetc ( fs );
        fputc ( ch, ft );
    }
```

Here, feof ( ) is a macro that returns a 0 if end of file is not reached. Hence we use the ! operator to negate this 0 to the truth value. When the end of file is reached, feof ( ) returns a non-zero value, ! makes it 0 and since now the condition evaluates to false, the while loop gets terminated.

Note that the following three methods for opening a file are same, since in each one of them, essentially a base address of the string (pointer to a string) is being passed to fopen ( ).

```
fp = fopen ( "PR1.C", "r" );
```

### Detecting Errors in Reading/Writing

Not at all times when we perform a read or write operation on a file, are we successful in doing so. So, there must be a provision to test whether our attempt to read/write was successful or not.

The standard library function `ferror()` reports any error that might have occurred during a read/write operation on a file. It returns a zero if the read/write is successful and a non-zero value in case of a failure. The following program illustrates the usage of `ferror()`:

```
#include <stdio.h>
int main( )
{
    FILE *fp;
    char ch;
    fp = fopen( "TRIAL", "w" );
    while ( !feof( fp ) )
    {
        ch = getc( fp );
        if ( ferror(fp) )
        {
            printf( "Error in reading file\n" );
            break;
        }
        else
            printf( "%c", ch );
    }
    fclose( fp );
    return 0 ;
}
```

In this program, the `fgetc()` function would obviously fail first time around since the file has been opened for writing, whereas `fgetc()` is attempting to read from the file. The moment the error occurs, `ferror()` returns a non-zero value and the `if` block gets executed. Instead of printing the error message using `printf()`, we can use the standard library function `perror()` which prints the error message specified by the compiler. Thus, in the above program the `perror()` function can be used as shown below.
