# Test Yourself

# 1. Fill in the blanks in each of the following:

+   a. The connection to an open file is represented either as a ________ or as a ________.
+   b. Five standard streams are ________, ________, ________, and ________.
+   c. The streams stdout and stderr are associated with the ________ for writing the output and the errors.
+   d. An object of the type ________ contains all the information required to control the stream.
+   e. ________ stream is an ordered sequence of the characters composed into lines, terminated by a new-line character.
+   f. If a stream is fully buffered, the characters are transmitted to the file when ________.
+   g. The mode string used to open an existing file in the text mode for update is ________.
+   h. When the end of the file is encountered, the function fgetc returns ________.
+   i. The current location of the file position indicator for the stream can be determined by using the functions ________ and ________.
+   j. The function call rewind(stream) is equivalent to the function call (void) fseek(stream, 0L, ________).
+   k. By default, the size of a buffer for a fully buffered stream is ________.
+   l. If the argument buf in a call to the function setbuf is a null pointer, I/O will be ________.

# 2. State whether each of the following is true or false. If false, explain why.

+   a. Standard streams are always present and need not be opened or closed.
+   b. In binary streams, any carriage return character that appears before a line feed character is dropped.
+   c. The standard streams stdout and stderr are not always defined.
+   d. By default, the stream stdout is line buffered.
+   e. The default buffer size for a stream is 512 and can be varied by using the function setbuf.
+   f. The function fseek is used to position the file position indicator within the file and to report the new location of the file position indicator.
+   g. A file must be opened before it is used.
+   h. It is possible to associate more than one stream with a file but not a stream with two files at a time.
+   i. All open streams must be explicitly closed before the successful termination of the program.
+   j. The mode string "rb" is the same as the mode string "+b".

# 3. Programming exercise:

+   a. Write a C program to count the number of lines present in a file.
+   b. Write a C program to count the number of occurrences of a given word in a file.
+   c. Write a C program to copy content of a file to another file, replacing each string of one or more blanks by a single blank.
+   d. Write a C program to reverse the content of a file. Use command line arguments to get the name of the file. Using a temporary file is allowed.
+   e. Write a C program to reverse the content of a file without using any temporary file. Use command line arguments to get the name of the file.