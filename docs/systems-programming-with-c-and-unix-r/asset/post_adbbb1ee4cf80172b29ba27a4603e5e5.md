
Clearing a bit gives the bit a value of 0, regardless of its initial value, and similarly leaves all the other bits unchanged. The act of querying a bit determines the current value of a bit, leaving all bit values unchanged. Each of these operations can be implemented in C as follows:

| Operation | C code |
| :--- | :--- |
| set Nth bit | x = x \| (1<<n); |
| clear Nth bit | x = x & (~(1<<n)); |
| read Nth bit | (x & (1<<n)) >> n |

When reading the Nth bit, the final right-shift operation results in a value of 1 or 0 regardless of which bit is being read. Without that final right-shift, the read value will be equal to the value of the bit position (the power of two of the bit place).

The following code demonstrates the setting, clearing, and reading bits:

```
char a;
int i;
a=17;
a |= (1 << 3); /* set 3rd bit */
printf("%d\n",a);
a &= ~(1<<4); /* clear 4th bit */
printf("%d\n",a);
for (i=7; i>=0; i--)
    printf("%d ",((a&(1<<i)) >> i)); /* read i'th bit */
printf("\n");
```

The result of executing this code is:

```
25
9
0 0 0 0 1 0 0 1
```

At the bit level, the result of the code is:

| C code | Operation | Bits in variable a | Base 10 value |
| :--- | :--- | :--- | :--- |
| a=17; | | 0 0 0 1 0 0 0 1 | 17 |
| a |= (1 << 3); | set bit 3 | 0 0 0 1 1 0 0 1 | 25 |
| a &= ~(1 << 4); | clear bit 4 | 0 0 0 0 1 0 0 1 | 9 |

## 2.3 Memory Map

In this section, we introduce the memory map concept. A memory map is a table, listing all the variables in a piece of code. The table includes the variable names, values, and memory addresses. The addresses indicate the sizes of the variables, in bytes. Each address is assumed to represent 1 byte. For example, consider the following code:

```
char a,b,c;
a=7;
b=-13;
c=0;
```

The memory map for this code could be written as follows:

| Label | Address | Value |
|---|---|---|
| a | 400 | 7 |
| b | 401 | -13 |
| c | 402 | 0 |

The starting address is not important; 400 was picked so that the range of values in the addresses differs significantly from the values in the variables, so that they are easier to read. The important thing to note in the address column is that each variable occupies only 1 byte. This is because a char variable is only 1 byte in size.

If variables of different types are used, then the address column should reflect their relative sizes. For example, consider the following code:

```
char a;
int b;
float c;
double d;
a=7;
b=-13;
c=0.1;
d=42.5;
```

The memory map for this code could be written as follows:

| Label | Address | Value |
|---|---|---|
| a | 400 | 7 |
| b | 401-404 | -13 |
| c | 405-408 | 0.1 |
| d | 409-416 | 42.5 |

In this example, we see the appropriate sizes of the different data types reflected in the address column. A char is 1 byte, an int and a float are both 4 bytes, and a double is 8 bytes in size.

It is important to remember that what resides in memory are bit patterns. In order to be interpreted as a value (or symbol), the appropriate bit model must be applied. Which model is determined by the data types. For example, consider the following code:

```
char a;
short int b;
char c;
a=6;
b=13;
c='6';
```

| Label | Address | Bits | Value/symbol |
|---|---|---|---|
| a | 400 | 0000 0110 | 6 |
| b | 401-402 | 0000 0000 0000 1101 | 13 |
| c | 403 | 0011 0110 | '6' |

This example emphasizes the difference between the symbol '6' and the integer value 6, which have different bit patterns. In most cases, it is not necessary to include the bit patterns in a memory map. One can differentiate between symbols and values using appropriate notation, such as enclosing symbols within single quotes (as in C coding).

A memory map can be used in a dynamic manner, keeping track of variable values as a piece of code executes. As a tool, it lets a programmer work through a piece of code to determine its result. For example, consider the following code:

```
int i,n;
n=0;
for (i=1; i<=4; i++)
    n+=i;
```

| Label | Address | Value |
|---|---|---|
| i | 400-403 | 1 2 3 4 5 |
| n | 404-407 | 0 1 2 3 4 10 |

Note that the final value of i in the memory map is 5, which is 1 beyond the loop bounds. This is because the loop is not terminated until the tested condition i<=4 is false, which is when i=5. This is a common programming mistake (recognizing the value of a loop counter after the loop terminates) that can be caught by working through code using a memory map.

The memory map can point out another common programming mistake. Consider the following code, which is intended to compute the sum of the first five even integers:

```
int i,sum;
for (i=1; i<=10; i++)
    if (i%2 == 0)
        sum=sum+i;
```

Have you spotted the coding error? Through a partial execution of the program, the memory map could be written as follows:

| Label | Address | Value |
|---|---|---|
| i | 400-403 | 1 2 |
| sum | 404-407 | ? |

In the first iteration, i=1, i/2 is equal to 1, and so the if statement fails. In the second iteration, i=2, i/2 is equal to 0, and so the if statement is true. The program now comes to the line that adds i to sum. However, sum has not previously been given a value. What is its current value? The answer is that the value is unknown. Every variable always has a value. There is no such thing as a "blank" variable; the wires storing the bits for the variable must have either high or low voltages, corresponding to 1's and 0's. However, because the program did not previously give this variable a value, the current value is unknown. It could be zero, or it could be anything. We can change the code to see this effect:

```
int i, sum;
printf("%d\n", sum);
for (i=1; i<=10; i++)
    if (i%2 == 0)
        sum=sum+i;
printf("%d\n", sum);
```

Executing this code yields (results will vary from machine to machine, and even moment to moment):

```
3457056
3457086
```

Executing the program again yields:

```
14852128
14852158
```

Additional executions of the program yield similarly strange numbers, always having a difference of 30. That difference is due to the desired calculation, while the rest of it is due to the original unknown value in the variable when the program started each time.

The examples shown in this section are relatively simple. The true power of a memory map becomes apparent when it is used to work with pointers, arrays, and structures. In Chapters 3 and 4, the memory map will be used repeatedly to look at these constructs.

## Questions and Exercises

1. Show the total number of bits used, and all the bit values, for the following variables:

```
char c=35;
char d='G';
int x=-42;
float f=17.25;
int i=1099563008;
double a=17.25;
```

2. Convert each of the following bit patterns into whole numbers. Assume the values are stored using the two's complement bit model.

- 00101101
- 01011010
- 10010001
- 11100011
- 0010100010110110
- 0110111100101011
- 1100101111001000
- 1000000010100011

3. Assume a real value is stored using a 4-byte floating point bit model, with 8 bits for the mantissa representing values of -127 to 128. Approximately what is the largest value that can be represented? Approximately what is the smallest fraction that can be represented?

4. Convert each of the following bit patterns into real numbers. Assume the values are stored using the floating point bit model.

- 00111111100000000000000000000000
- 01000010010010101100011110001110
- 11000001000101010110110000010010
- 11000111100010100010011101000000

5. Use the following lines of code to start a program:

```
#include <stdio.h>
main()
{
    char n[10];
    int x;
    printf("Enter a three-digit nonnegative number : ");
    scanf("%s",n);
    .
    .
    .
    printf("The number is %d\n",x);
}
```

Write code that performs the conversion from the ASCII bit model for the variable n to the magnitude-only bit model for the variable x. You may assume that the user enters exactly three digits for the input. (Hint: what are the magnitude only values for the bit patterns that represent the ASCII numeric symbols?)

6. What does 10011001 represent?
