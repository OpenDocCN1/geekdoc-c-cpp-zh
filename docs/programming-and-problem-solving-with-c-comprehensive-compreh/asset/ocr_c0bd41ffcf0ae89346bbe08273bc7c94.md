```
struct Files
{
1stream: inFile;
ostream: outFile;
};
```

# # SOFTWARE MAINTENANCE CASE STUDY: Changing a Loop Implementation

MAINTENANCE TASK: Remember the Rich Uncle case study in Chapter 7? This problem counted the number of times certain characters were used in a text file. Now that we know how to implement modules as functions, let's rewrite the program. Rather than looking at the code, we go back to the top-down design.

+   Main Level 0
+   - Open files for processing
+   - IF file not opened okay
+   - Write error message
+   - Return 1
+   - Get a character
+   - DO
+   - Process character
+   - Get a character
+   - WHILE (more data)
+   - Print table
+   - Close files

Let's incorporate the file processing within a separate module, which takes the name of the file as a parameter.

+   PrepareFile (In/out: text)
+   - Prompt for file name
+   - Read file name
+   - Open file
+   - IF file not opened okay