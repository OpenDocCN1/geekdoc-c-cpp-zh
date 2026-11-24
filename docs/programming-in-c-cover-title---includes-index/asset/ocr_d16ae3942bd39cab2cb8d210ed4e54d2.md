The piece of code in Program 10-8 illustrates the use of the function fseek on an update stream.

| Line Prog 10-8.c | abc.txt (before the execution of the program) |
| :--- | :--- |
| 1 //Use of the function fseek on an update stream | I will file nomination papers for assembly elections at 10:00 AM. |
| 2 #include<stdio.h> | |
| 3 #include<conio.h> | |
| 4 #include<stdlib.h> | |
| 5 main() | |
| 6 { | |
| | Output window |
| | I will file nomination papers for assembly elections at 10:00 AM. |
| | abc.txt (after the execution of the program) |
| | I will file nomination papers for assembly elections at 10:00 AM. |
| 7 { | Remarks: |
| 8 FILE *fp; | • The file abc.txt is opened in the "r+" mode, i.e. update mode |
| 9 char ch; | • The content of the stream pointed to by fp as it appears to the C program will be |
| 10 fp=fopen("abc.txt","r+"); | |
| 11 if(fp==NULL) | I will file nomination papers for assembly elections at 10:00 AM.\n^Z |
| 12 { | • The fseek function in line number 19 positions the |
| 13 printf("Unable to open the file\n"); | file position indicator 10 characters towards the left |
| 14 printf("Unable to continue\n"); | of SEEK_END whence position. This is shown as: |
| 15 getch(); | New Position SEEK_END |
| 16 exit(); | |
| 17 } | |
| 18 else | |
| 19 { | |
| 20 fseek(fp, -10L, SEEK_END); | I will file nomination papers for assembly elections at 10:00 AM.\n^Z |
| 21 fputc('T', fp); | • The function fputc writes the character 'T' to the |
| 22 fseek(fp,0L, SEEK_SET); | stream at the position indicated by the file position |
| 23 while((ch=fgetc(fp))!=EOF) | indicator. The character 'T' overwrites the char- |
| 24 putchar(ch); | acter '0' present in the stream |
| 25 } | • Note that till now, the character 'T' has overwritten |
| 26 fclose(fp); | the character '0' in the stream only and not in the |
| } | file, because the data of the stream have not yet |
| | been flushed to the file |
| | • Observe this fact by tracing the program and check- |
| | ing the content of the file abc.txt after the execution |
| | of the statement in line number 20 but before the |
| | execution of the statement in line number 21 |
| | • The call to the function fseek in line number 21 posi- |
| | tions the file position indicator at the beginning of |
| | the file. Before repositioning, the unwritten buff- |
| | ered data are written to the file |
| | • After execution of the statement in line number |
| | 21, check the content of the file to see that 'T' ac- |
| | tually overwrites '0' in the file |
| | • The while loop prints all the characters present in |
| | the file |

Program 10-8 | A program that illustrates the use of the function fseek

b. The function fsetpos: The function fsetpos is declared in the header file stdio.h as:

```
int fsetpos(FILE *stream, fpos_t *pos);
```