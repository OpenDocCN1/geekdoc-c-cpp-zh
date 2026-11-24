
- a. The function fflush: The function fflush is declared in the header file stdio.h as:

```
int fflush(FILE *stream);
```

The important points about the function fflush are as follows:

- i. If the stream pointed to by stream is an input stream, the function fflush clears the buffer associated with it.
- ii. If the stream pointed to by stream is an output stream, the function fflush transmits the characters present in the buffer associated with the stream to the file.
- iii. If the stream is a NULL pointer, the function fflush performs the flushing action on all open streams.
- iv. The function fflush sets the error indicator for the stream stream and returns EOF if an error occurs, otherwise it returns zero.

- b. The function flushall: The function flushall is declared in the header file stdio.h as:

```
int flushall(void);
```

The important points about the function flushall are as follows:

- i. The function flushall clears all buffers associated with the open input streams and writes all buffers associated with open output streams to the respective files.
- ii. Any read operation following the call to the function flushall reads new data into the buffers from the input files.
- iii. The function flushall returns an integer that is equal to the number of open input and output streams.

## 10.5 File Type

In the previous sections, we have seen that streams provide an efficient and convenient interface to perform file I/O. Streams are objects of the type FILE defined in the header file stdio.h. Since streams are so important it is worth exploring the inner details of the structure type FILE.

The definition of the structure type FILE is as follows:

```
typedef struct
{
    short level;                //<fill/empty buffer level
    unsigned flags;             //</File status flags
    char fd;                    //</File descriptor
    unsigned char hold;         //</Ungetc character if no buffer
    short bsize;                //</Buffer size
    unsigned char *buffer;      //</Data transfer buffer
    unsigned char *curp;        //</Current active pointer
    unsigned int istemp;        //</Temporary file indicator
    short token;                //</Used for validity checking
} FILE;
```

The structure FILE contains several pieces of information like: a pointer to a buffer, so that the file can be read in large chunks; a count to the number of characters left in the buffer; a pointer to the next character position in the buffer; the file descriptor; and flags describing read/write mode, error status and end-of-file indication, etc.

The descriptions of the various members of the structure type FILE are as follows:

- 1. Buffer level: The member level is of short int type. It describes the number of characters left in the buffer that are not yet read.

Program 10-16 uses the level member of the FILE type to illustrate that new line character is left in the standard input stream stdin when a string is read by using the function scanf, while no character is left in the stream if the string is read by using the function gets.

| Line | Prog 10-16.c | Output window |
| :--- | :--- | :--- |
| 1 | //Different ways to read a string | Two different ways to read a string |
| 2 | #include<stdio.h> | Enter string: Member |
| 3 | #include<conio.h> | No. of characters left after using scanf is 1 |
| 4 | main() | Enter string: Level |
| 5 | { | No. of characters left after using gets is 0 |
| 6 | char str1[20],str2[20]; | The strings entered are: |
| 7 | printf("Two different ways to read a string\n"); | Member Level |
| 8 | printf("Enter string:\n"); | |
| 9 | scanf("%s",str1); | |
| 10 | printf("No. of characters left after using scanf is %d\n",stdin->_level); | |
| 11 | fflush(stdin); | |
| 12 | printf("Enter string:\n"); | |
| 13 | gets(str2); | |
| 14 | printf("No. of characters left after using gets is %d\n",stdin->_level); | |
| 15 | printf("The strings entered are:\n"); | |
| 16 | printf("%s %s",str1,str2); | |
| 17 | } | |

Program 10-16 | A program that illustrates the application of the level member

- 2. File status flags: The member flags is of unsigned int type. It indicates the current status of the stream.

Table 10.4 lists the definition of flag bits along with their description.

| S.No | File status flags | Description |
| :--- | :--- | :--- |
| 1. | #define _F_RDWR 0x0003 | File is opened for reading/writing |
| 2. | #define _F_READ 0x0001 | File is opened for reading only |
| 3. | #define _F_WRT 0x0002 | File is opened for writing only |
| 4. | #define _F_BF 0x0004 | Stream is fully buffered |
| 5. | #define _F_LBF 0x0008 | Stream is line buffered |
| 6. | #define _F_ERR 0x0010 | Error indicator flag for the stream |
| 7. | #define _F_EOF 0x0020 | End-of-file indicator flag for the stream |
| 8. | #define _F_BIN 0x0040 | Stream is opened in binary mode |
| 9. | #define _F_IN 0x0080 | Data are incoming |
| 10. | #define _F_OUT 0x0100 | Data are outgoing |
| 11. | #define _F_TERM 0x0200 | File is a terminal |

Program 10-17 uses the end-of-file indicator flag to determine whether the end of file has been reached or not instead of using the macro EOF or the function feof.

| Line | Prog 10-17.c | abc.txt |
|---|---|---|
| 1 | // Copy content of one file to another file | File Management |
| 2 | #include<stdio.h> | cde.txt (after the execution of the program) |
| 3 | #include<conio.h> | File Management |
| 4 | #include<stdlib.h> | Remarks: |
| 5 | main() | • The code presents a third way to check for the end-of-file condition |
| 6 | { | • The other two ways are: |
| 7 | FILE *f1, *fp2; | i. Use of EOF character |
| 8 | char ch; | ii. Use of the function feof |
| 9 | f1=fopen("abc.txt","r"); | • The macro _F_EOF has the value 0x0020 |
| 10 | fp2=fopen("cde.txt","w"); | • Hence, both of them can be interchangeably used as in line numbers 20 and 23 |
| 11 | if(f1==NULL || fp2==NULL) | |
| 12 | | |
| 13 | printf("Problem in reading or writing a file\n"); | |
| 14 | printf("Unable to continue\n"); | |
| 15 | getch(); | |
| 16 | exit(0); | |
| 17 | } | |
| 18 | else | |
| 19 | { | |
| 20 | while((f1->flags & _F_EOF) != _F_EOF) | |
| 21 | { | |
| 22 | ch=fgetc(f1); | |
| 23 | if((f1->flags & 0x0020) != 0x0020) | |
| 24 | putc(ch,fp2); | |
| 25 | } | |
| 26 | } | |
| 27 | fcloseall(); | |
| 28 | } | |

Program 10-17 | A program that illustrates the use of the EOF flag bit of the flag member

Similarly, other flag bits can also be checked to infer the information about the configuration and the status of the stream. Program 10-18 checks the flag bits to determine whether the stream is opened for reading, writing or update.

| Line | Prog 10-18.c | Output window |
|---|---|---|
| 1 | //Check whether a stream/ file is opened for reading, writing or update | File is opened for reading |
| 2 | #include<stdio.h> | Remark: |
| 3 | main() | • Change the mode string used in the function fopen to "a" and "w" and then re-execute the code |
| 4 | { | |
| 5 | FILE *fp; | |
| 6 | fp=fopen("abc.txt","r"); | |
| 7 | if((fp->flags & _F_RDWR) != _F_RDWR) | |
| 8 | printf("File is opened for update\n"); | |
| 9 | else | |
| 10 | if((fp->flags & _F_READ) == _F_READ) | |
| 11 | printf("File is opened for reading\n"); | |
| 12 | else | |
| 13 | if((fp->flags & _F_WRT) == _F_WRT) | |
| 14 | printf("File is opened for writing\n"); | |
| 15 | fclose(fp); | |
| 16 | } | |

Program 10-18 | A program that checks various bits of the member flag to determine the configuration of the stream

- 3. File descriptor: File descriptor is a unique non-negative integer used to identify an open file. The value of a file descriptor can range from 0 to FOPEN_MAX. FOPEN_MAX is a macro defined in the header file stdio.h. It describes the maximum number of files that a process (i.e. a program in execution) can open simultaneously. The file descriptor values for the standard streams have already been defined and are shown in Table 10-5.

| S.No | Standard stream | File descriptor value |
|---|---|---|
| 1. | stdin | 0 |
| 2. | stdout | 1 |
| 3. | stderr | 2 |
| 4. | stdaux | 3 |
| 5. | stdprn | 4 |

- 4. Hold character: The member hold holds the character returned by the ungetc function, if there is no buffer. The function ungetc is declared in the header file stdio.h as:

```
int ungetc(int c, FILE *stream);
```

- The important points about the function ungetc are as follows:
- i. The ANSI C standard guarantees pushback of only one character at a time.
- ii. The ungetc function returns the character pushed back or EOF if the operation fails.

Suppose it is required to read the characters from a stream up to (but not including) the next colon. The function fgetc can be used to read characters until a colon is read and then function ungetc can be used to push the colon back onto the stream. Program 10-19 illustrates such use of the function ungetc.

| Line | Prog 10-19.c | abc.txt | Output window |
|---|---|---|---|
| 1 | //Use of the function ungetc | Segment:Offset | |
| 2 | #include<stdio.h> | Output window | |
| 3 | #include<conio.h> | | |
| 4 | #include<stdlib.h> | Segment | |
| 5 | main() | The character that is pushed back is : | |
