+   2. Before the stream is closed, any unwritten data present in the stream buffer are written to the file (i.e. stream is flushed). Any unread buffered data are discarded.
+   3. A call to the function fclose disassociates the stream from the file and any buffer set by the functions setbuf or setvbuf is disassociated from the stream. The memory allocated to the buffer** is deallocated, if it was allocated automatically.
+   4. After the stream is closed, the link between the automatic and the file is broken. No further I/O can be performed from the file unless the stream is reopened.
+   5. The function fclose returns zero if the stream is closed successfully and EOF ## if an error occurs. For instance, an error occurs if the disk gets full, when the function fclose flushes the remaining buffered data to the file before closing the stream.

The piece of code in Program 10-1 illustrates the usage of the function fclose.

| Line | Prog 10-1.c | Output window |
| :--- | :--- | :--- |
| 1 | //The function fclose | File your tax return on time |
| 2 | #include<stdio.h> | Remarks: |
| 3 | #include<conio.h> | • The function fclose in line number 7 closes the standard stream stdout |
| 4 | main() | • After the stream stdout is closed, the link between the stream and the file (i.e. screen) is broken. No further output can now take place via the stream stdout |
| 5 | { | • Thus, the string "Let the country progress" in line number 8 does not get printed on the screen |
| 6 | printf("File your tax return on time\n"); | |
| 7 | fclose(stdout); | |
| 8 | printf("Let the country progress"); | |
| 9 | } | |

# Program 10-1 | A program that illustrates the use of the function fclose

The function fclose closes a specific stream. However, if the number of streams is more, all the user-defined streams can be closed in a single function call by using the function fcloseall. The function fcloseall closes all the open streams except the standard streams, i.e. stdin, stdout, stderr, stdaux and stdprn. The function fcloseall is declared in the header file stdio.h as:

```
int fcloseall(void);
```

The important points about the function fcloseall are as follows:

+   1. The function fcloseall closes all the open streams (except the standard streams) and the corresponding files.
+   2. The association between all the streams (except the standard streams) and their corresponding files is broken. Any buffered unwritten data present in the stream are written to the corresponding files, and the buffered unread data are discarded.
+   3. The function fcloseall returns zero if all the streams are closed successfully and EOF if an error is detected.
+   4. It is better to close each stream separately so that the problems with the individual streams can be identified.
+   5. All open streams are automatically closed when the program terminates successfully. When the program terminates abnormally either due to a call to the function abort or

*Refer Section 10.4.13 for a description on the usage of automatic and explicit buffers used by the streams for I/O buffering.
** Refer Section 10.4.6 for a description on EOF.