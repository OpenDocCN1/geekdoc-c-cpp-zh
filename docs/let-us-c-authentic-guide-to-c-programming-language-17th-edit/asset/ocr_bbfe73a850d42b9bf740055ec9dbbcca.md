On execution of this program it displays the contents of the file 'PR1.C' on the screen. Let us now understand how it does the same.

# Opening a File

The basic logic of the program is as follows:

+   (a) Read a character from file.
+   (b) Display the character read on the screen.
+   (c) Repeat steps (a) and (b) for all characters in the file.

It would be quite inefficient to access the disk every time we want to read a character from it. It would be more sensible to read the contents of the file into a buffer while opening the file and then read the file character by character from the buffer rather than from the disk. This is shown in Figure 19.1.

![](bbox=[0.15, 0.4, 0.85, 0.55])

Figure 19.1

Same argument also applies to writing information in a file. Instead of writing characters in the file on the disk one character at a time, it would be more efficient to write characters in a buffer and then finally transfer the contents from the buffer to the disk.

Before we can read (or write) information from (to) a file on a disk we must open the file. To open the file we have called the function fopen( ). It would open a file 'PR1.C' in 'read' mode, which means that we would be reading the contents of the file. In fact fopen( ) performs three important tasks when you open the file in 'r' mode:

+   (a) Firstly, it searches the file to be opened, on the disk.
+   (b) Then it loads the file from the disk into a buffer.
+   (c) It sets up a character pointer which points to the first character of the buffer.
+   (d) It sets up a FILE structure and returns its address.