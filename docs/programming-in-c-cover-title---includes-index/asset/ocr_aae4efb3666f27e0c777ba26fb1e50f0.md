b. The function feof returns a non-zero value (i.e. true) if the end-of-file indicator flag for the stream is set (i.e. end of file has been reached).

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
| 14 | print("Unable to continue\n"); | • Observe the presence of the character γ at the end of the file new.txt. It is an end-of-file character. |
| 15 | getch(); | • The reason behind its presence in the file new.txt is that the function feof return true only when the end-of-file condition has been reached and the end-of-file indicator flag is set |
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