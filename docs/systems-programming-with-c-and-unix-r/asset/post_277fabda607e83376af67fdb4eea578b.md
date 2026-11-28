
7. Suppose that account identification numbers are written using nine digits, for example, 972-54-5990. What C variable type should be used to store these? Why?

8. Money in the United States is valued according to dollars and cents, where dollars can have any nonnegative whole value and cents can have a whole value from 0 to 99. What C variable type should be used to store monetary values? Why?

9. What is the output of the following code?
```c
unsigned char x,y,z;
x=15;
y=35;
z=133;
x=x|64;
y=y&3;
z=z-1;
printf("%d %d %d\n",x,y,z);
```

10. What is the output of the following code?
```c
int x=7;
x=(x*16)<<1;
printf("%d\n",x);
```

11. What is the output of the following code?
```c
char i;
double d;
int t;
for (i='z'; i>='w'; i--)
for (d=1.0; d<=1.5; d+=0.1)
if (d+1.3 > 0)
t++;
printf("%d\n", t);
```

12. What is the output of the following code?
```c
int i, j;
j=0;
for (i=1; i<100; i=i<<1)
{
if (j % 5 > 1)
j++;
printf("%d %d\n",i,j);
}
```

13. What is the output of the following code?
```c
int i,j,k;
j=0;
k=32;
for (i=100; i>0; i-=10)
{
    if (k/4 > 0)
    j-=k;
    if (i < 70 && i >= 40)
    k<<=1;
    else
    k>>=1;
    printf("%d %d %d\n",i,j,k);
}
```

14. Using the sign-magnitude bit model, shifting to the left is the same as what simple mathematical operation? How about shifting to the right? (Hint: write out a few examples by hand, and look at both the binary and base 10 values.)

15. Write a program that lets a user manipulate bits individually in a 4-byte variable. The program should begin with all bits having a value of zero. The program should enter a loop where it prints out the current bit values as a single integer using the two's complement bit model. It should then prompt the user to either set a bit, clear a bit, or exit. If the user desires to set a bit or clear a bit, then the program should prompt the user for which bit, change the appropriate value, and then cycle back to the beginning of the loop. Setting a bit changes its value to 1 regardless of its current value; clearing a bit changes its value to 0 regardless of its current value.

16. Write a program that allows the user to perform simple arithmetic in binary. Upon starting, the program should tell the user that it is a binary math program, along with brief instructions on how to use the program. The program should then enter a loop, where it gives a prompt, such as “input:”. Upon receiving input from the user, the program should process it, report the output result (or error), and loop back to the prompt. This should continue until the user gives the keyphrase to exit the program (the keyphrase is of your choosing; good choices are “quit”, “end”, “exit”, etc.).

Input from the user should be of the form BSB, where B represents a binary number and S represents a mathematical symbol. There should be no spaces between the three parts (the two B’s and the S). A binary number should consist of seven 0’s and 1’s, for example, 1101100. The bits represent sign-magnitude, not two's complement. The mathematical symbol should be from the set + - / * %. These symbols correspond to their natural use in the C language: addition, subtraction, division, multiplication, and modulus.

If the user inputs a binary number with more than seven digits, the program should report an error (and the error message should be meaningful). If the user inputs a mathematical symbol outside the expected set, the program should report an error. If the input provided by the user is not of the form BSB (e.g., if it is only SB, or only B), then the program should report an error. All error messages should be meaningful in their context, telling the user what was wrong with the input.

If a grammatically correct input is received, the program should convert the two binary numbers to base 10 and perform the given operation. The program should then convert the result back to binary and report it to the user. For example:

```
Input: 0000101+0001100
00100001
```

If the mathematical operation given by the user results in an answer requiring more than 7 bits to represent, the program should report an error message of bit overflow. If the mathematical operation given by the user is invalid (e.g., a divide by zero), the program should report a relevant error message.

17. Write a memory map for the following code. Show all values at the end of execution of the program.

```c
#include <stdio.h>
main()
{
int i;
double d;
char s[10];
s[0]='f'; s[1]='r'; s[2]='o'; s[3]='g';
d=0.0;
for (i=0; i<4; i++)
d+=(double)(s[i]-'a');
}
```

## Arrays and Strings

Beyond the four basic data types (char, int, float, double), the C language supports some advanced data constructs. These include arrays, strings, pointers and structures. Like the basic data types, each of these advanced data constructs is intended to store something different:

| Data construct | Intended to store: |
| :--- | :--- |
| array | list of same-type values |
| string | text |
| pointer | address of another variable |
| structure | group of mixed-type values |

An array is intended to group together a list of values, all of the same type, under one variable name. It is much easier to code computations on an array than on a list of independently named variables:

```
for (i=0; i<100; i++)   /* array coding */
   sum=sum+qty[i];
```

```
sum=qty1+qty2+qty3...   /* without an array */
```

A structure is intended to group together an assortment of values of different types under a single variable name. Like an array, it makes it easier to code computations. A string is intended to group together a series of character symbols under one variable name. It is closely related to an array, but because it is intended only for text data, a number of functions have been crafted to perform text-specific operations on strings. A pointer is intended to hold the address of another variable, to provide a “gateway” or path of indirect access to the other variable. It is used most often in passing values between pieces of code (functions). This chapter examines arrays and strings; pointers and structures are discussed in the next chapter.

It is assumed that the reader is familiar with the basic syntax and use of arrays and strings (although this will be briefly reviewed). The first purpose of this chapter is to describe how arrays and strings work, by examining how they are constructed in memory. To accomplish this, we will use the memory map. An understanding of how each data construct resides in memory is useful for program design, and especially debugging. The second purpose of this chapter is to describe the functions provided by the C standard library that operate on string data. Once familiar with the concepts of strings, a programmer saves time and effort by using this system resource.

### 3.1 • Arrays

An array is a construct used to store a set of values using only one variable name. Each of the values occupies a cell. Every cell in the array is the same size, meaning it occupies the same amount of memory. The size of each cell is dictated by the data type (char, int, float, double) given in the variable declaration. The number of cells is also given in the variable declaration. Here are some examples:

```c
int a[2];    /* 2 cells, each cell 4 bytes (32 bits) */
float b[3];  /* 3 cells, each cell 4 bytes (32 bits) */
double c[4]; /* 4 cells, each cell 8 bytes (64 bits) */
char d[5];   /* 5 cells, each cell 1 bytes (8 bits) */
```

Cells are accessed using indices, with syntax similar to that used in the variable declarations. For example:

```c
a[0]=5;
b[1]=4.0;
c[2]=14.7;
d[4]='a';
```

The memory map for these code segments could be written as:

| Label | Address | Value |
| :--- | :--- | :--- |
| a[0] | 400–403 | 5 |
| a[1] | 404–407 | |
| b[0] | 408–411 | |
| b[1] | 412–415 | 4.0 |
| b[2] | 416–419 | |
| c[0] | 420–427 | |
| c[1] | 428–435 | |
| c[2] | 436–443 | 14.7 |
| c[3] | 444–451 | |
| d[0] | 452 | |
| d[1] | 453 | |
| d[2] | 454 | |
| d[3] | 455 | |
| d[4] | 456 | 'a' |

Most of the cells in the arrays were not given values in this code example. Therefore their values are unknown. It is convenient to leave these entries blank in the memory map table. This does not mean that they do not have a value, just that their values are unknown (see Chapter 2).

When accessing an array, the index used should be from zero to one less than the total number of cells in the array. These are called the *array bounds*. However, the C language does not check to make sure that program code stays within the array bounds. It is possible to compile and execute code that goes outside the array bounds. For example, if we add the following code to that from above:

```c
b[4]=15.9;
printf("%lf\n", b[4]);
```

Even though index 4 is past the array bounds for the variable b, the output of this code still produces the expected output:

15.900000

Why did it work? Looking at the memory map, one can see what happens. The four bytes after b[2] can be accessed using the name b[3]:
