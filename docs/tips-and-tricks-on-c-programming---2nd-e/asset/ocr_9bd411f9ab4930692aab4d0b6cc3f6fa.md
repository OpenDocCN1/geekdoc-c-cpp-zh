Macro call is process before compilation , but function is process during run time of the program.

# Q. 75. What is the difference between writing header file using “ ” and < > ?

# Answer

If the file is included using <>, such as <stdio.h>, the preprocessor searches the included file from the standard include path, but if the file is included using “ ”, such as “stdio.h”, the preprocessor searches the included file from standard include path and current working directory.

# Q. 76. What is the difference between startup and exit pragma?

# Answer

Any function is included in startup pragma, that is executed first before control goes inside main function, but any function is included in exit pragma, that is executed once control leaves the scope of the main function.

# Q. 77. What is the use of C preprocessor?

# Answer

C preprocessor processes some parts of the C program before compilation.

# STRUCTURES AND UNIONS

# Q. 78. What is the self-referential structure?

# Answer

When a structure is nested within the same structure and the