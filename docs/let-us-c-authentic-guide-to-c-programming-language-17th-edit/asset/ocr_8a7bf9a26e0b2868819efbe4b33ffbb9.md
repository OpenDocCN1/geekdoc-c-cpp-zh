And here is a sample run of the program...

```
Enter a few lines of text!
Shining and bright, they are forever,
so true about diamonds,
more so of memories,
especially yours!

File contents after being read now:
Shining and bright, they are forever,
so true about diamonds,
more so of memories,
especially yours!
```

During execution, after entering each string hit Enter. To terminate the execution of the loop, hit Enter at the beginning of a line. This creates a string of zero length, which the program recognizes as the signal to end the loop.

We have set up a character array to receive a string; the fputs() function writes the contents of this array to the file. Since fputs() does not automatically add a newline character to the end of the string, we must do this explicitly to make it easier to read the string back from the file.

While reading the file, the function fgets() takes three arguments. The first is the address where the string is stored, and the second is the maximum length of the string. This argument prevents fgets() from reading in too long a string and overflowing the array. The third argument, is the pointer to the structure FILE. On reading a line from the file, the string would contain the line contents a '\n' followed by a '\0'. Thus the string is terminated by fgets() and we do not have to terminate it specifically. When all the lines from the file have been read, we attempt to read one more line, in which case fgets() returns a NULL.

# Text Files and Binary Files

All the programs that we wrote in this chapter so far worked on text files. A text file contains only textual information like alphabets, digits