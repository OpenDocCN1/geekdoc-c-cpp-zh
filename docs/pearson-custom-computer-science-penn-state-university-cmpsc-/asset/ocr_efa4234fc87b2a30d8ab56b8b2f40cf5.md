# Figure 12 Writing data to a file

![](bbox=[0.25, 0.13, 0.8, 0.33])

# Figure 13 Reading data from a file

![](bbox=[0.25, 0.38, 0.8, 0.58])

This section discusses ways to create programs that write data to files and read data from files. When a file is used by a program, three steps must be taken.

+   1. Open the file—Opening a file creates a connection between the file and the program. Opening an output file usually creates the file on the disk and allows the program to write data to it. Opening an input file allows the program to read data from the file.
+   2. Process the file—Data is either written to the file (if it is an output file) or read from the file (if it is an input file).
+   3. Close the file—After the program is finished using the file, the file must be closed. Closing a file disconnects the file from the program.

# Types of Files

In general, there are two types of files: text and binary. A text file contains data that has been encoded as text, using a scheme such as ASCII or Unicode. Even if the file contains numbers, those numbers are stored in the file as a series of characters. As a result, the file may be opened and viewed in a text editor such as Notepad. A binary file contains data that