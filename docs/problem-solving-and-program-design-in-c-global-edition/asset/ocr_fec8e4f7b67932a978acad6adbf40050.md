# Quick-Check Exercises

+   1. A ________ file consists of a stream of character codes; a ________ file is a sequence of values of any type represented exactly as they would be in main memory.

+   2. For each of these library functions, indicate whether it is used in processing binary or text files.
+   
+   fread\tputc
+   fscanf\tfwrite
+   getc\tfprintf

+   3. What file pointer name(s) does a C program associate with the keyboard? With the screen?

+   4. C makes no type distinction between file pointers accessing text files and those accessing binary files. True or false?

+   5. Write a prototype for a function `fscanf_student` that reads from a text input file the value of a structure of type `student_t`. The function does _not_ open the input file; the function assumes the file is already open.

+   6. Write a prototype for a function `fread_student` that reads from a binary input file the value of a structure of type `student_t`. The function does _not_ open the input file; the function assumes the file is already open.

+   7. The ________ character separates a ________ into lines, and the ________ character appears at the end of a file.

+   8. What is the use of the `sizeof` operator?

+   9. Comment on the correctness of this statement: It is more efficient to use a text file because the computer knows that each component is a single character that can be copied into a single byte of main memory; with a binary file, however, the size of the components may vary.

+   10. Consider the following code segment, and then choose the correct “next” statement from the two options given. Indicate how you know which is the right choice. If you can’t determine which is right, explain what additional information you would need in order to decide.

```
FILE *inp;
int n;

inp = fopen("data.in", "r");

"next" option 1
fread(&n, sizeof (int), 1, inp);

"next" option 2
fscanf(inp, "%d", &n);
```