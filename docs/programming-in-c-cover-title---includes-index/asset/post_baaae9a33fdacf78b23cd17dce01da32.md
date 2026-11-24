
| Line | Code | Remarks |
| :--- | :--- | :--- |
| 6 | { | The characters present in the stream buffer are: |
| 7 | FILE *fp; | Offset: |
| 8 | char ch; | Remarks: |
| 9 | char str[20]; | • By default, the opened streams are buffered and the buffer size is 512 |
| 10 | fp=fopen("abc.txt","r"); | • The function setbuf in line number 11 is used to make the stream pointed to by fp unbuffered |
| 11 | setbuf(fp,NULL); | • The while loop reads the character from the stream fp, till the colon is read |
| 12 | ch=fgetc(fp); | • The function ungetc in line number 18, pushes the character ',' back on to the stream fp |
| 13 | while(ch!=-1) | • The member fp holds the ungetc character. Thus, ',' is printed by the function printf in line number 19 |
| 14 | { | • Note that the member hold holds the character, if the stream is unbuffered |
| 15 | printf("%c",ch); | • Comment the function setbuf in line number 11 and then check the result |
| 16 | ch=fgetc(fp); | |
| 17 | } | |
| 18 | ungetc(ch, fp); | |
| 19 | printf("\nThe character that is pushed back is %c\n",fp->hold); | |
| 20 | fgets(str, 20, fp); | |
| 21 | printf("The characters present in the stream buffer are\n"); | |
| 22 | puts(str); | |
| 23 | } | |

## Program 10-19 | A program that illustrates the use of the function ungetc

- 5. Buffer size: The member bsize is of type short int. It specifies the size of the buffer used by the stream. Program 10-20 uses the member bsize to illustrate that the standard output stream stdout is unbuffered if not redirected, and by default the size of the buffer used for a buffered stream is 512.

| Line | Prog 10-20.c | Output window |
| :--- | :--- | :--- |
| 1 | //The size of buffer | Buffer size for the stream stdout is 0 |
| 2 | #include<stdio.h> | Buffer size for the stream fp is 512 |
| 3 | main() | Remarks: |
| 4 | { | • The stream stdout is unbuffered, if not redirected |
| 5 | | • Thus, the buffer size for the stream stdout is 0 |
| 6 | FILE *fp; | • User-defined streams by default are buffered and the buffer size is 512 |
| 7 | fp=fopen("abc.txt","r"); | • Thus, the buffer size for the stream fp is 512 |
| 8 | printf("Buffer size for the stream stdout is %d\n", fp->bsize); | |
| 9 | printf("Buffer size for the stream fp is %d\n", fp->bsize); | |
| 10 | fclose(fp); | |

## Program 10-20 | A program that illustrates the use of the member bsize

- 6. Buffer: The member buffer is a character pointer to data buffer used by the stream for I/O buffering.

- 7. Current active pointer: The member curp is a pointer to the next character position in the buffer. The macros getc and putc use curp to read and write the character to the stream. The description of the definitions of the macros getc and putc is as follows:

  - i. The macro getc: The macro getc is defined in the header file stdio.h as:

  ```
  #define getc(f) (((--(f)->level) >= 0) ? (unsigned char)*(f)->curp++ : fgetc(f))
  ```

  The getc macro reduces the buffer level and compares it to be greater than equal to zero. If it evaluates to true, it returns the character pointed to by curp and advances the pointer curp else if the level becomes negative, it calls the function fgetc to replenish the buffer.

  - ii. The macro putc: The macro putc is defined in the header file stdio.h as:
  #define putc(c) (((++(f)->level) < 0) ? (unsigned char)(f)->curp++=(c): fputc((c),f))
  The macro putc places character c in the buffer at the location pointed to by curp and then advances the pointer.

## 10.6 Files and Command Line Arguments

Program 10-5 copies the content of one file to another file. Every time the program is executed, it copies the content of file abc.txt to the file new.txt. Thus, the program is inflexible. We require a program that can copy the content of any given source file to any destination file. This can be done by getting the names of the source and destination files at the run time instead of hard coding them in the program. One way to get the names of the source file and destination file at the run time is by using the command line arguments. Program 10-21 illustrates the use of the command line argument in the development of the general file copy application.

| Line | Prog 10-21 filecopy.c | Command window |
| :--- | :--- | :--- |
| 1 | //File copy program that makes use of command line arguments | c:\tc\bin>filecopy source.txt destination.txt |
| 2 | #include<stdio.h> | source.txt (before the execution of the program) |
| 3 | #include<conio.h> | Confidence is as vital to success as oxygen is to the body. |
| 4 | #include<stdlib.h> | destination.txt (after the execution of the program) |
| 5 | main(int argc, char *argv[]) | Confidence is as vital to success as oxygen is to the body. |
| 6 | { | Remark: |
| 7 | FILE *fp1, *fp2; | • Instead of file names, argv[1] and argv[2] |
| 8 | char ch; | are given as arguments in the calls to |
| 9 | if(argc!=3) | the function fopen |
| 10 | { | |
| 11 | printf("Usage: filecopy sourcefile destinationfile"); | |
| 12 | getch(); | |
| 13 | exit(); | |
| 14 | } | |
| 15 | } | |
| 16 | fp1=fopen(argv[1], "r"); | |
| 17 | fp2=fopen(argv[2], "w"); | |
| 18 | if(fp1==NULL || fp2==NULL) | |
| 19 | { | |
| 20 | printf("Some problem occurred \n"); | |
| 21 | printf("Unable to continue"); | |
| 22 | getch(); | |
| 23 | exit(); | |
| 24 | } | |
| 25 | while(!feof(fp1)) | |
| 26 | { | |

```
27      if(feof(fp1)) putc(ch, fp2);
28      }
29      fcloseall();
30      }
```

## Program 10-21 | A program to copy the content of one file to another

## 10.7 Summary

- 1. The console input-output is preferred in interactive programs where the amount of data input-output is small.
- 2. If a program deals with input-output of a large volume of data, file input-output is convenient and less time consuming as compared to console input-output.
- 3. C performs the input-output in a device-independent form by treating each physical device as a file.
- 4. A file can be a data set that can be read or written repeatedly (such as a disk file), or a stream of bytes received from or sent to a peripheral device (such as a keyboard or display).
- 5. In C, files are referred to by their file names.
- 6. A file must be opened before any operation can be performed on it.
- 7. The connection to an open file is represented either as a stream or as a file descriptor.
- 8. Streams provide a high-level interface to perform file input-output.
- 9. Files can be opened by using the function fopen. Opening a file associates a stream with it.
- 10. Five standard streams namely stdin, stdout, stderr, stdaux and stdprn are already open when a program is executed and are available for use. These streams need not be opened or closed.
- 11. A stream can be opened for input, output or both.
- 12. A file can be opened in a text mode or a binary mode. Accordingly, the corresponding associated stream can be a text stream or a binary stream.
- 13. Text streams are interpreted while binary streams are uninterrupted.
- 14. A stream can be unbuffered, line buffered or fully buffered.
- 15. Streams are objects of the type FILE. Generally, they are manipulated by using objects of the type FILE*, i.e. pointer to a stream.
- 16. A stream can be closed by using the function fclose. Closing a stream breaks the association between the stream and the file.
- 17. The function fcloseall closes all the open streams except the standard streams.
- 18. Input from a stream can be taken by using the functions: fgetc, fgets, fscanf, fread, etc.
- 19. Output to a stream can be given by using the functions: fputc, fputs, fprintf, fwrite, etc.
- 20. The file position indicator for the associated stream indicates where in the file the stream is currently reading or writing.
- 21. The current location of a file position indicator can be determined by using the functions: ftell or fgetpos.
- 22. The value of the file position indicator can be changed by using the functions: fseek, fsetpos or rewind.
- 23. Streams can be flushed using the functions: fflush or flushall.
