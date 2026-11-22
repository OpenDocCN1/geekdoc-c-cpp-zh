# Pointers to Files

As an alternative to input/output redirection, C allows a program to explicitly name a file from which the program will take input or write output. To use files in this way, we must declare pointer variables of type FILE *. The statements

```
FILE *inp; /* pointer to input file */
FILE *output; /* pointer to output file */
```

declare that file pointer variables inp and output will hold information allowing access to the program’s input and output files, respectively.

The operating system must prepare a file for input or output before permitting access. This preparation is the purpose of the calls to function fopen in the statements

```
inp = fopen("distance.txt", "r");
output = fopen("distout.txt", "w");
```

The first assignment statement opens (prepares for access) file distance.txt as a source of program input and stores the necessary access value in the file pointer variable inp. The "r" in the first call to fopen indicates that we wish to read (scan) data from the file opened. Because the second assignment statement includes a "w", indicating our desire to write to distout.txt, output is initialized as an output file pointer.

The next two statements demonstrate the use of the functions fscanf and fprintf, file equivalents of functions scanf and printf.

```
fscanf(inp, "%lf", &item);
fprintf(output, "% .2f\n", item);
```

Function fscanf must first be given an input file pointer like inp. The remainder of a call to fscanf is identical to a call to scanf: It includes a format string and an input list. Similarly, function fprintf differs from function printf only in its requirement of an output file pointer like output as its first argument. Like scanf, function fscanf returns either the number of items read or a negative value (EOF) if the end of file character is detected.

When a program has no further use for its input and output files, it closes them by calling function fclose with the file pointers.

```
fclose(inp);
fclose(output);
```

Figure 6.2 shows a program that inputs a collection of numbers from a file indata.txt and writes each number rounded to two decimal places on a separate line of file outdata.txt. We show a sample file indata.txt and the resulting file outdata.txt after the program.