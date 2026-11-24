

| Line | Prog 10-3.c | abc.txt |
|---|---|---|
| 1 | //Read the content of a file | If you file your waste paper basket for fifty years, you have a public library |
| 2 | #include<stdio.h> | Output window |
| 3 | #include<conio.h> | If your file your waste paper basket for fifty years, you have a public library |
| 4 | #include<stdlib.h> | Remarks: |
| 5 | main() | • The prototype of the function exit is available in the header file stdlib.h |
| 6 | { FILE *fp; | • The function fopen opens the data file abc.txt in read mode |
| 7 | char ch; | • Since no path information is provided and only file name is given, the data file is assumed to be present in the current working directory |
| 8 | fp=fopen("abc.txt","r"); | • If the data file is present there, it is successfully opened and a stream is associated with it. The pointer to the stream is assigned to the variable fp |
| 9 | if(fp==NULL) | • If the data file is not found, the function fopen fails and returns a NULL pointer |
| 10 | { | • The if statement in line number 10 checks whether the file is successfully opened or not |
| 11 | printf("Unable to read the file\n"); | • If the file is successfully opened, the while loop in the else body reads and prints all the characters till end of file, i.e. EOF character is encountered |
| 12 | getch(); | • It is important to note that the expression ch=fgetc(fp) must be parenthesized since the logical negation operator (i.e. !) has higher precedence than the assignment (i.e. =) operator |
| 13 | exit(0); | • The macro getc can also be used in place of the function fgetc |
| 14 | } | • In line number 22, the function fclose closes the stream and disseminates it from the file |
| 15 | else | |
| 16 | { | |
| 17 | while((ch=fgetc(fp))!=EOF) | |
| 18 | { | |
| 19 | printf("%c",ch); | |
| 20 | } | |
| 21 | fclose(fp); | |
| 22 | } | |
| 23 | } | |

Program 10-3 | A program that reads the content of a file and displays it on the screen

## 10.4.4 Character Output

The function fputc and the macro putc are used to write a character to the stream. The function fputc is declared in the header file stdio.h as:

```
int fputc(int c, FILE * stream);
```

The important points about the usage of fputc and putc are as follows:

- 1. The function fputc writes the character specified by the argument c to the output stream pointed to by the argument stream at the position indicated by the associated file position indicator for the stream.
- 2. The file position indicator is advanced appropriately.
- 3. The function fputc firstly converts the character c to the type unsigned char and writes it to the stream stream.
- 4. The function fputc returns the character written. If a write error occurs, the error indicator for the stream is set and the function fputc returns EOF.
- 5. The macro putc is just like the function fputc, except that it is implemented as a macro. The macro putc is defined in the header file stdio.h as:
  `#define putc(c,f) (((f)->_level < 0) ? (unsigned char)(*(f)->_ptr++ = (c)) : putc((c),f))`
- 6. The macro putchar is used to output a character to the stream stdout. It is defined in the header file stdio.h as:
  `#define putchar putc(c), stdout`

The code segment in Program 10-4 illustrates the use of the function fputc to write a string to a file.

| Line | Prog 10-4.c | Output window |
|---|---|---|
| 1 | //Write a string to a file | Enter the string you want to write to the file: UNIX has its weak points but its file system is not one of them. |
| 2 | #include<stdio.h> | |
| 3 | #include<conio.h> | |
| 4 | #include<stdlib.h> | |
| 5 | main() | abc.txt (after the execution of the program) |
| 6 | { | UNIX has its weak points but its file system is not one of them. |
| 7 | FILE *fp; | Remarks: |
| 8 | char str[255]; | • The function fopen opens the data file abc.txt in the write mode |
| 9 | int i=0; | • Since no path information is provided and only file name is given, the file is assumed to be present in the current working directory |
| 10 | fp=fopen("abc.txt","w"); | • If the data file is present there, the data file will be overwritten. If it is not present, data file will be created. |
| 11 | if(fp==NULL) | • In line number 23, the function fputc writes the characters present in the string str to the stream pointed to by fp iteratively |
| 12 | { printf("Unable to create the file \n"); | • Note that till this point, characters are written to the stream and not to the data file abc.txt |
| 13 | getch(); | • In line number 25, the function fclose closes the stream pointed to by fp and disassociates it from the file. Before this disassociation occurs, the characters available in the stream are actually written to the data file |
| 14 | exit(0); | • The macro putc can be used in place of the fputc in line number 23 |
| 15 | } | • Note that there is no need to explicitly place EOF character at the end of file like null character (i.e. '\0') is placed at the end of strings |
| 16 | else | |
| 17 | { | |
| 18 | printf("Enter the string that you want to write the file\n"); | |
| 19 | gets(str); | |
| 20 | while(str[i]!='\0') | |
| 21 | { | |
| 22 | fputc(str[i++],fp); | |
| 23 | } | |
| 24 | fclose(fp); | |
| 25 | } | |
| 26 | } | |
| 27 | } | |

Program 10-4 | A program that writes a string to a file

The code segment in Program 10-5 illustrates the use of the functions fgetc and fputc to copy content of one file to another.

| Line | Prog 10-5.c | c:\\abc\\abc.txt (before the execution of the program) |
|---|---|---|
| 1 | //Copy content of one file to another file | Desolation is a file, and the endurance of darkness is preparation for great light. |
| 2 | #include<stdio.h> | |
| 3 | #include<conio.h> | |
| 4 | #include<stdlib.h> | |
| 5 | main() | Current working directory: c:\\abc\\bin |
| 6 | { | c:\\abc\\new.txt (after the execution of the program) |
| 7 | FILE *fpt1,*fpt2; | Desolation is a file, and the endurance of darkness is preparation for great light. |
| 8 | char ch; | |
| 9 | fpt1=fopen("c:\\abc\\abc.txt","r"); | |
| 10 | fpt2=fopen("c:\\new.txt","w"); | |
| 11 | if(fpt1==NULL || fpt2==NULL) | |
| 12 | { | |
| 13 | printf("Problem in reading or writing a file\n\r"); | Remarks: |
| 14 | printf("Unable to continue\n\r"); | • The content of a file can be copied to another file by iteratively copying all the characters present in it |
| 15 | getch(); | • Let us assume that the current working directory is c:\\abc\\bin |
| 16 | exit(1); | • In line number 9, the absolute path and the file name are given to the function fopen. It will open the data file abc.txt present in the directory (folder in Windows) c:\\abc in read mode and associates a stream pointed to by fpt1 with it |
| 17 | } | • Note that double slashes are used while writing the path name because a single slash forms an escape sequence, e.g. \\t is an escape sequence |
| 18 | else | • In line number 10, the relative path and the file name are given to the function fopen. It will look for the file new.txt in the parent directory of c:\\abc\\bin, i.e. in c:\\abc |
| 19 | { | • If the file is present, it will be overwritten else a new file will be created |
| 20 | while((ch=fgetc(fpt1))!=EOF) | • The while loop in line number 20 reads character from the stream pointed to by fpt1 and writes it to the stream pointed to by fpt2. All the characters are read and written iteratively |
| 21 | { | • The function fcloseall closes all the open streams. Before the streams are closed, they are flushed. Thus, the execution of this function actually writes the characters available in the fpt2 to the file new.txt |
| 22 | fputc(ch,fpt2); | |
| 23 | } | |
| 24 | fcloseall(); | |
| 25 | } | |
| 26 | } | |

Program 10-5 | A program that copies the content of one file to another

The code segment in Program 10-6 appends the content of a file at the end of another file.

| Line | Prog 10-6.c | abc.txt (before the execution of the program) |
|---|---|---|
| 1 | //Copy content of one file at the end of another file | I am still learning. |
| 2 | #include<stdio.h> | |
| 3 | #include<conio.h> | new.txt (before the execution of the program) |
| 4 | #include<stdlib.h> | We learn by doing. |

