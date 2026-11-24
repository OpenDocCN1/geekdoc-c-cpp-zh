| Line | Prog 10-14.c | Output window |
| :--- | :--- | :--- |
| 54 | printf("%-20s %-20s %-15s\n", p_person_name_first_name, | |
| 55 | p_person_name_last_name, p_mobile_no). | |
| 56 | } | |
| 57 | fclose(p); | |
| 58 | } | |

Program 10-14 | A program that illustrates the use of the functions fread and fwrite

# 10.4.13 Stream Buffering and Flushing the Streams

In the previous sections, we have discussed various functions used to read characters from, or write characters to, a stream. However, how these characters are transmitted to the program (during an input operation) or to the file (during an output operation) depends upon the stream buffering. Three common choices for stream buffering are: no buffering, line buffering and full buffering. Accordingly, the streams are: unbuffered, line buffered or fully buffered.

If a stream is unbuffered, the characters written to the stream are immediately transmitted to the program (during an input operation) or the file (during an output operation). If the stream is line buffered, the characters present in the stream are transmitted to the destination when a new line character is encountered. When the stream is fully buffered, the characters present in the stream are transmitted to the destination when the stream gets full (i.e. in a block of size equal to the buffer size).

It is very important to properly understand stream buffering while designing a user interface for a program. Otherwise, the output may not appear when it is desired or it might appear when it is not intended. The important points about stream buffering are as follows:

+   1. When opened, a stream by default is fully buffered if and only if it is not connected to an interactive device.
+   2. If an opened stream is connected to an interactive device, by default it is line buffered.
+   3. For a buffered stream, the buffer to be used for I/O operation is automatically allocated. However, the functions setbuf and setbuf can be used to specify a buffer that should be used by the stream for I/O buffering.
+   4. By default, the size of the automatically allocated buffer for a buffered stream is given by the macro BUFSIZ, defined in the header file stdio.h. The macro BUFSIZ expands to an integer constant 512. Thus, by default the size of the automatically allocated buffer for a buffered stream is 512.
+   5. The streams can be configured to have a behavior that differs from the default behavior. Whether an opened stream should be unbuffered, line buffered or fully buffered, which buffer is to be used for I/O buffering and what should the size of the buffer be, can be explicitly specified by using the functions setvbuf and setbuf.

a. The function setvbuf: The function setvbuf is declared in the header file stdio.h as:

```
int setvbuf(FILE *stream, char *buf, int mode, size_t size);
```

The important points about the usage of the function setvbuf are as follows:

+   i. The function setvbuf may be used only after the stream pointed to by stream has been associated with a file and before any operation is performed on the stream.