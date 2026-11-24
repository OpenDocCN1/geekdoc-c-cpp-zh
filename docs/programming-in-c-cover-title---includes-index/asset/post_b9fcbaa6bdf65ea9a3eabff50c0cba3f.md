
- b. The function feof returns a non-zero value (i.e. true) if the end-of-file indicator flag for the stream is set (i.e. end of file has been reached).

Consider the code to copy content of one file to another listed in Program 10-5. The mentioned code checks the EOF character to determine whether end of file has been reached. As discussed, looking for EOF is not the best way to determine the end-of-file condition because EOF can also be returned by a file I/O function if some error occurs. Thus, the code listed in Program 10-5 is rewritten in Program 10-10 by using the function feof to determine the end-of-file condition.

| Line | Prog 10-10.c | abc.txt |
| :--- | :--- | :--- |
| 1 | // Copy content of one file to another file | Desolation is a file, and the endurance of darkness is preparation for great light. |
| 2 | #include<stdio.h> | |
| 3 | #include<conio.h> | |
| 4 | #include<stdlib.h> | |
| 5 | main() | new.txt (after the execution of the program) |
| 6 | { | Desolation is a file, and the endurance of darkness is preparation for great light. |
| 7 | FILE *fp1, *fp2; | γ |
| 8 | char ch; | Remarks: |
| 9 | fp1=fopen("abc.txt","r"); | • The file abc.txt is opened in the read mode and the stream pointed to by fp1 is associated with it |
| 10 | fp2=fopen("new.txt","w"); | • The file new.txt is opened in the write mode and the stream pointed by fp2 is associated with it |
| 11 | if(fp1==NULL || fp2==NULL) | • If the function fopen successfully opens the files, the program will proceed else the program will be terminated by the call to the function exit |
| 12 | { | • The while loop reads all the characters from the stream fp1 and writes them to the stream fp2 |
| 13 | printf("Problem in reading or writing a file\n"); | • The function fcloseall closes all the opened streams and flushes the characters present in the buffer of the streams, if any |
| 14 | printf("Unable to continue\n"); | • Observe the presence of the character γ at the end of the file new.txt. It is an end-of-file character. |
| 15 | getch(); | • The reason behind its presence in the file new.txt is that the function feof returns true only when the end-of-file condition has been reached and the end-of-file indicator flag is set |
| 16 | exit(); | • Refer Section 10.5 for a description on the end-of-file indicator flag |
| 17 | } | • Thus, in line number 22, the function fgetc reads the end-of-file character from the stream fp1. In line number 23, the function fputc writes the read end-of-file character to the stream fp2 and then the while expression evaluates to false and the loop terminates |
| 18 | else | • Change the statement written in line number 23 to if(!feof(fp1)) fputc(ch,fp2); so that the end-of-file character does not get written to the file new.txt |
| 19 | { | |
| 20 | while(!feof(fp1)) | |
| 21 | { | |
| 22 | ch=fgetc(fp1); | |
| 23 | fputc(ch,fp2); | |
| 24 | } | |
| 25 | fcloseall(); | |
| 26 | } | |
| 27 | } | |

- 2. The function ferror: The function ferror is declared in the header file stdio.h as:
int ferror(FILE * stream);
The important points about the function ferror are as follows:
- a. The function ferror tests the error indicator flag for the stream pointed to by the stream.
- b. The function ferror returns a non-zero value (i.e. true) if the error indicator flag for the stream is set (i.e. an error has occurred).

## 10.4.7 Line Input

The function fgets is used to read a character from a stream. However, many programs interpret input on the basis of lines. These programs require the use of the functions that can read a line of text from a stream. The C library has function fgets that can read a line of text from a stream. It is declared in the header file stdio.h as:

```
char *fgets(char * s, int n, FILE * stream);
```

The important points about the usage of function fgets are as follows:

- 1. The function fgets reads characters from the stream pointed to by stream into the array pointed to by s. It stops either by reading n-1 characters or a new line character.
- 2. The file position indicator is moved appropriately.
- 3. The new line character is retained and the null character is appended to mark the end of the string.
- 4. The function fgets returns s if successful.
- 5. If end of file (i.e. EOF) is encountered and no character has been read into the array, the content of the array remain unchanged and a null pointer is returned.
- 6. If a read error occurs, the content of array s is indeterminate and a null pointer is returned.

| Line | Trace | Prog 10-11.c | After trace step 2: abctxt | Output window |
|---|---|---|---|---|
| 1 | | //Use of the function fgets #include<stdio.h> | | Nostalgia is a file that removes the rough edges from the good old days edges from the good old days |
| 2 | | main() | | |
| 3 | ➜ | { | Nostalgia is a file that\n removes the rough\n edges from the good old days vr\2 | Remarks: |
| 4 | | FILE *fp; | | |
| 5 | | { | | |
| 6 | ➜ | char str[50]; * p; | | |
| 7 | ➜ | fp=fopen("abc.txt","r"); | | |
| 8 | ➜ | p=fgets(str, 35, fp); | After trace step 3: abctxt Nostalgia is a file that\n removes the rough\n edges from the good old days vr\2 | |
| 9 | ➜ | printf(str); | | • The function fgets in line number 8 terminates after reading the '\n' character from the stream pointed to by fp. The '\n' character is retained. This can be confirmed by looking at the contents of str after trace step 3 |
| 10 | ➜ | p=fgets(str, 15, fp); | | |
| 11 | ➜ | printf(str); | | |
| 12 | ➜ | p=fgets(str, 15, fp); | | |
| 13 | ➜ | printf(str); | | |
| 14 | ➜ | p=fgets(str, 50, fp); | After trace step 5: abctxt Nostalgia is a file that\n removes the rough\n edges from the good old days vr\2 | |
| 15 | ➜ | printf(str); | | |
| 16 | ➜ | p=fgets(str, 10, fp); | | |
| 17 | ➜ | printf(str); | | |
| 18 | ➜ | } | | |
| | | str="removes the ro"<br>p="removes the ro"<br>After trace step 7: abc.txt<br>Nostalgia is a file that\n removes the rough\n edges from the good old days\n str="ugh from the good old days\n p=NULL<br>After trace step 9: abc.txt<br>Nostalgia is a file that\n removes the rough\n edges from the good old days\n str="edges from the good old days\n p="edges from the good old days<br><br>After trace step 11: abc.txt<br>Nostalgia is a file that\n removes the rough\n edges from the good old days\n str="edges from the good old days\n p=NULL | • The function fgets in line numbers 12 and 14 terminates after reading the '\n' character from the stream pointed to by fp<br>• The function fgets in line number 16 encounters end of file and no character has been read. Thus, the contents of the character array str remain the same. This can be confirmed by looking at the contents of str after trace steps 9 and 11<br>• Also, the function fgets on encountering end of file returns a null pointer. Look at the value of p after trace step 11 |

Program 10-11 | A program that illustrates the use of the fgets function

## 10.4.8 Line Output

A line of text can be written to a stream by using the function fputs. The function fputs is declared in the header file stdio.h as:

```
int fputs(char *s, FILE *stream);
```

The important points about the usage of the function fputs are as follows:

- 1. The function fputs writes the string pointed by the pointer s to the stream pointed to by stream.
- 2. The terminating null character (i.e. '\0') of the string is not written to the stream.
- 3. The successful execution of the function fputs returns a non-negative value. If a write error occurs, EOF is returned.

| Line | Prog 10-12.c | Output window |
|---|---|---|
| 1 | //Usage of fputs function | The value returned by the function fputs is 11 |
| 2 | #include<stdio.h> | |
| 3 | #include<conio.h> | abc.txt (after the execution of the program) |
| 4 | #include<stdlib.h> | Hello Readers |
| 5 | main() | |
| 6 | { | |
| 7 | FILE *fp; | |
| 8 | int i; | |
| | | Hello Readers<br>Remarks:<br>• The function fputs in line number 18 writes the string "Hello Readers" to the stream pointed to by fp |
