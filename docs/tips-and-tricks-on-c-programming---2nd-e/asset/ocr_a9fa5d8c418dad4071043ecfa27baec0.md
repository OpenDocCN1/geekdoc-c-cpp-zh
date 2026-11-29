+   3. The contents of a file is stored in data block of disk.

+   4. The active file pointer write_ptr and read_ptr move automatically to next character when any read/write operation is perform.

+   5. When a stream is not associated in memory its file descriptor value is -1.

+   6. getc returns -1 when it reads ctrl+z character.

+   7. EOF is a macro whose expansion is -1 which is End of File indicator.

+   8. File handling is possible using std.library and system calls.

+   9. Read/Write operation using std.library and system call are possible in buffer instead of file.

+   10. When a program is loaded by default stdin, stdout, stderr are also loaded.

+   11. fwrite and fread only works with low level file.

+   12. There are three file opening modes, such as read, write and append.

+   13. Program takes input from different input devices, such as keyboard, scanner, and mouse. Where as command line is used as another input media to a program.

+   14. In command line argument process use argument counter, argument vector and environment vector.

+   15. Space is used as a separator from one parameter to another parameter in command line argument.

+   16. Every parameter in command line argument is of string types.