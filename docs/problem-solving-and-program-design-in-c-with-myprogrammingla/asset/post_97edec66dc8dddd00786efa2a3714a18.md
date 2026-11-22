
This chapter begins with a discussion of pointers and highlights some of their uses in C. We will see how pointers can be used to store a memory cell address and access or modify the contents of this cell through indirect reference. We will also learn how to use file pointers to enable a program to access input and output files.

In Chapter 3, you learned how to write the separate modules—functions—of a program. The functions correspond to the individual steps in a problem solution. You also learned how to provide inputs to a function and how to return a single output. In this chapter, you learn how to write functions that can return multiple outputs. You will also learn how to write programs that use several functions to build modular program systems.

## 6.1 Pointers and the Indirection Operator

pointer or pointer variable a memory cell that stores the address of a data item.

The declaration
float *p;
identifies p as a **pointer variable** of type “pointer to float.” This means that we can store the memory address of a type float variable in p.

### Pointer Type Declaration

| | |
|---|---|
| **SYNTAX** | type *variable; |
| **EXAMPLE** | float *p; |
| **INTERPRETATION** | The value of the pointer variable p is a memory address. A data item whose address is stored in this variable must be of the specified type. |

### EXAMPLE 6.1

The declaration statements

```c
int m = 25;
int *itemp;        /* a pointer to an integer */
```

allocate storage for an int variable (m) and a pointer variable (itemp). The following statement stores the memory address of m in pointer itemp. It applies the

### FIGURE 6.1 Referencing a Variable Through a Pointer

![](img/944e01ebbdc28f505e9d5f582696b394_339_0.png)

unary address-of operator & to variable m to get its address, which is then stored in itemp.

```
itemp = &m; /* Store address of m in pointer itemp */
```

This is the same & operator that we have applied to variables in the input list of a scanf statement.

Figure 6.1 is a diagram of the situation that results after the above assignment assuming that variable m is associated with memory cell 1024. Because it makes no difference to a program which memory cell is used, we represent the address in a pointer by drawing an arrow from the pointer (itemp) to the variable (m) that it points to.

> indirect reference accessing the contents of a memory cell through a pointer variable that stores its address

### Indirect Reference

The label below the arrow in Fig. 6.1 shows that we can use *itemp to reference the cell selected by pointer itemp. When the unary indirection operator * is applied to a pointer variable, it has the effect of following the pointer referenced by its operand. This provides an indirect reference to the cell that is selected by the pointer variable. Table 6.1 shows the values of some pointer references for Fig. 6.1.

### EXAMPLE 6.2

For the declarations shown earlier, the statement

```c
*itemp = 35;
```

stores 35 in the variable m that is pointed to by itemp. The statement

```c
printf("%d", *itemp);
```

displays the new value of m (35). The statement

```c
*itemp = 2 * (*itemp);
```

doubles the value currently stored in m, the variable pointed to by itemp. Note that the parentheses are inserted for clarity but are not needed.

| Reference | Cell Referenced | Cell Type (Value) |
|---|---|---|
| itemp | gray shaded cell | pointer (1024) |
| *itemp | cell in color | int (25) |

### Pointers to Files

As an alternative to input/output redirection, C allows a program to explicitly name a file from which the program will take input or write output. To use files in this way, we must declare pointer variables of type FILE *. The statements

```c
FILE *inp; /* pointer to input file */
FILE *output; /* pointer to output file */
```

declare that file pointer variables inp and output will hold information allowing access to the program’s input and output files, respectively.

The operating system must prepare a file for input or output before permitting access. This preparation is the purpose of the calls to function fopen in the statements

```c
inp = fopen("distance.txt", "r");
output = fopen("distout.txt", "w");
```

The first assignment statement opens (prepares for access) file distance.txt as a source of program input and stores the necessary access value in the file pointer variable inp. The "r" in the first call to fopen indicates that we wish to read (scan) data from the file opened. Because the second assignment statement includes a "w", indicating our desire to write to distout.txt, output is initialized as an output file pointer.

The next two statements demonstrate the use of the functions fscanf and fprintf, file equivalents of functions scanf and printf.

```c
fscanf(inp, "%lf", &item);
fprintf(output, "% .2f\n", item);
```

Function fscanf must first be given an input file pointer like inp. The remainder of a call to fscanf is identical to a call to scanf: It includes a format string and an input list. Similarly, function fprintf differs from function printf only in its requirement of an output file pointer like output as its first argument. Like scanf, function fscanf returns either the number of items read or a negative value (EOF) if the end of file character is detected.

When a program has no further use for its input and output files, it closes them by calling function fclose with the file pointers.

```c
fclose(inp);
fclose(output);
```

Figure 6.2 shows a program that inputs a collection of numbers from a file indata.txt and writes each number rounded to two decimal places on a separate line of file outdata.txt. We show a sample file indata.txt and the resulting file outdata.txt after the program.

### FIGURE 6.2 Program Using File Pointers

```c
/* Inputs each number from an input file and writes it
* rounded to 2 decimal places on a line of an output file.
*/
#include <stdio.h>

int
main(void)
{
	FILE *inp; /* pointer to input file */
	FILE *outp; /* pointer to output file */
	double item;
	int input_status; /* status value returned by fscanf */

	/* Prepare files for input and output */
	inp = fopen("indata.txt", "r");
	outp = fopen("outdata.txt", "w");

	/* Input each item, format it, and write it */
	input_status = fscanf(inp, "%lf", &item);
	while (input_status == 1) {
		fprintf(outp, "%.2f\n", item);
		input_status = fscanf(inp, "%lf", &item);
	}

	/* Close the files */
	fclose(inp);
	fclose(outp);

	return (0);
}
```

**File indata.txt**
```
344 55 6.3556 9.4
43.123 47.596
```

**File outdata.txt**
```
344.00
55.00
6.36
9.40
43.12
47.60
```

## EXERCISES FOR SECTION 6.1

### Self-Check

- 1. Trace the execution of the following fragment.

```c
int m = 10, n = 5;
int *mp, *np;
mp = &m;
np = &n;
*mp = *mp + *np;
*np = *mp - *np;
printf("%d %d %d %d\n", m, *mp, n, *np);
```

- 2. Given the declarations

```c
int m = 25, n = 77;
char c = '*';
int *itemp;
```

describe the errors in each of the following statements.

```c
m = &n;
itemp = m;
*itemp = c;
*itemp = &c;
```

### Programming

- 1. Add statements to Fig. 6.2 that count the number of items input and write the count (an integer) as the last line of the output file. Why can’t you write the count as the first item of the output file?

## 6.2 Functions with Output Parameters

Argument lists provide the communication links between the main function and its function subprograms. Arguments make functions more versatile because they enable a function to manipulate different data each time it is called. So far, we know how to pass inputs to a function and how to use the return statement to send back one result value from a function. This section describes how programmers use output parameters to return multiple results from a function.

When a function call executes, the computer allocates memory space in the function data area for each formal parameter. The value of each actual parameter is stored in the memory cell allocated to its corresponding formal parameter. Or, we can use the address-of operator (&) to store the actual parameter’s address, that is, a pointer to the actual parameter instead of its value. Next, we discuss how a function uses pointers and the indirection operator (*) to return results to the function that calls it.
