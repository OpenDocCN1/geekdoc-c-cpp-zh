| Line | Trace | Prog 10-15.c | Tracing | Output window |
| :--- | :--- | :--- | :--- | :--- |
| | | | After trace step 7: arr="a single file\n" Output Window: Fairways are narrow you have to walk down them in a single file | • After trace step 3, there will be No Output on the screen because stdout is now buffered and neither the buffer has got full nor it is flushed
• After trace step 4, the string will be printed onto the screen because the buffer is flushed by using the function flush
• After trace step 5, the string "you have to walk down \n" is placed in the buffer and will not be transmitted to the screen
• While executing trace step 6, by placing the characters "them \n", the buffer got full, hence it is flushed
• Thus, after the execution of trace step 6, the buffer i.e. arr contents are "a single file" |
| \multicolumn{5}{c}{Program 10-15 | A program that illustrates the use of the function setvbuf} |

b. The function setbuf: The function setbuf is declared in the header file stdio.h as:

```
void setbuf(FILE * stream, char * buf);
```

The important points about the usage of the function setbuf are as follows:

+   i. If the argument buf is not a null pointer, the function setbuf specifies that the I/O will be fully buffered and an array pointed by buf will be used for I/O buffering. The size of the array pointed to by buf must be BUFSIZ.
+   
+   ii. If the argument buf is a null pointer, I/O will be unbuffered.
+   
+   iii. The function setbuf returns no value.
+   
+   iv. Thus, except that it returns no value, the function setbuf is equivalent to the function setbuf invoked with the values _IOFBF for mode and BUFSIZ for size, or if buf is a null pointer, with the value _IONBF for mode.

6. As seen in Program 10-15, the characters from a buffered output stream are transmitted to the file when the buffer gets full (in the case of fully buffered streams) or when new line character is encountered (in the case of line-buffered streams). However, even if these conditions are not met, the characters from a stream can be transmitted to the file by flushing the buffer associated with the stream. Similarly, for a buffered input stream, the characters present in the stream can be cleared by flushing the buffer associated with the stream. The buffers associated with the streams can be flushed by using the library functions flush and flushall.