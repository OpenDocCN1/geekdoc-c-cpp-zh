
## Maximum and Minimum Magnitudes

The maximum and minimum values of data types are not limitless. For instance, <limits.h> specifies the minimum and maximum magnitudes for integers and characters. Since char is stored in a byte, it is as good as a short integer. The char can be stored as an unsigned character, which means all the eight bits can be used to store it. The maximum value of an 8-bit number is 255 when all bits are 1. If it is a signed char, the first bit will be reserved for storing the sign. The sign bit will be 0 for a positive number and 1 for a negative number. The integer values of signed and unsigned chars are given below:

- CHAR_BIT 8 bits in a char
- SCHAR_MAX + 127 maximum value of signed char
- SCHAR_MIN - 128 minimum value of signed char
- UCHAR_MAX 255 maximum value of unsigned char

## Various Integer Types

Integer means signed integer. The data type integer occupies either 2 bytes or 4 bytes depending on the implementation of the program development environment. The most significant bit is reserved for sign. It will be '0' for a positive number and '1' for a negative number. We can use the sign bit also for holding the value. In such cases, the variable will be called unsigned int. The maximum value of an unsigned int will be double of int because we are using MSB also for storing the value. The minimum value will obviously be 0. The long int obviously uses 4 bytes or 32 bits. The number of bytes required to store long int will be at least equal to int. The magnitudes of long can also be doubled by using an unsigned long integer, denoted as unsigned long. Unless otherwise specified, integers or long integers will be signed, i.e., the first bit will be reserved for the sign.

For smaller values we can use short int or simply short. It occupies two bytes. There is also another type known as unsigned short. The typical storage sizes, i.e., the quantum of memory to be allocated and value ranges of each type of integers are given in Table 3.3.

### Table 3.3 Integer types

| Type | Storage size | Value range |
|---|---|---|
| unsigned char | 1 byte | 0 to 255 |
| signed char | 1 byte | -128 to 127 |
| int | 2 or 4 bytes | -32,768 to 32,767 or -2,147,483,648 to 2,147,483,647 |
| unsigned int | 2 or 4 bytes | 0 to 65,535 or 0 to 4,294,967,295 |
| short | 2 bytes | -32,768 to 32,767 |
| unsigned short | 2 bytes | 0 to 65,535 |
| long | 4 bytes | -2,147,483,648 to 2,147,483,647 |
| unsigned long | 4 bytes | 0 to 4,294,967,295 |

To get the exact size of a type or a variable on a particular platform, you can use the sizeof operator. The expressions sizeof(type) yields the storage size of the object or type in bytes.

It would be better to learn slowly and steadily. We will therefore postpone discussions about float to a little later in the chapter.

## VARIABLES AND CONSTANTS

A program to find the square of integer 5 is given below.

```
/*Example E3x1.c*/
/*program to find square of 5*/
#include <stdio.h>
int main ()
{
printf ("square of %d= %d", 5, 5*5);
}
```

c:\DJGPP\myfiles>e3x1
square of 5= 25

We have now achieved the objective of finding the square of 5. Here, 5 is a constant. Later on, we may want to find the square of another number, say 7, for instance. We would have to write the same program again replacing 5 by 7 and then compile and run it. This would waste a lot of time. To save time, we can therefore write a general-purpose program as given below:

```
/*Example E3x2.c*/
/*program to find square of any given number*/
#include <stdio.h>
int main ()
{
int num;
printf ("Enter the integer whose square is to be found\n") ;
scanf ("%d", &num) ;
printf ("square of %d= %d", num, num*num) ;
}
```

Here, we define num as an integer variable. When “&” precedes num, it indicates the memory address of num. At the first printf, the message appears as it is and the cursor goes to the next line because of the new line character \n at the end of the message but before the closing quotation mark. The next statement is new to you. It is used to receive an integer typed on the console. You can type in any integer number, and the number typed will be stored in the memory at the memory location named “num”. The purpose of the statement is therefore to get the integer (because of the appearance of %d within quotes) and store it at the memory address “num”. The next statement prints the number typed and its square.

When we execute the program, the following message appears on the monitor:
Enter the integer whose square is to be found
Since we want to find the square of 25, type:

25

Promptly the reply is shown:
square of 25 = 625

The next time we may want to find the square of another number, say 121, simply run the program and when prompted, type 121 to get the answer.

Here, the number whose square has to be found out has been declared as a variable. The variable has a name and is stored at the location pointed to by the variable name. Therefore the execution of the program for finding out the square of any number is easy with the above modification as in the above example.

Variables and constants are fundamental data types. A variable can be assigned only one value at a time, but can change value during the program execution. A constant, as the name indicates, cannot be assigned a different value during program execution. For instance, PI, if declared as a constant, cannot have its value varied in a given program. If PI has been declared as a constant = 3.14, it cannot be reassigned any value in the program. Programs may declare a number of constants. Variables are similarly useful for any programming language. If PI has been declared as a variable, then it can be changed in the program to any value. This is one difference between a variable and a constant. Whether an identifier is constant or variable depends on how it is declared. Both variables and constants belong to any one of the data types, like int and float. The convention in C is to indicate the names of constants by upper-case letters.

E.g., PI
SIGMA

Variable names are on the other hand, indicated by lower-case letters.

E.g., int a;
float xy;

Constants and variables are stored in the memory of the program. A memory consists of large number of cells with address in hexadecimal number format. In order to make programming easy we coin a name for each variable. This name may correspond to an address expressed in hexadecimal numbers. However, the programmer does not have to worry about the exact address in hexadecimal number. We address it in the name coined by us during storage and retrieval. The operating system knows what we mean by the address of the constant or variable. For instance, in the above program we store the variable num in its address &num. So, the computer during one execution may store num at a location 1000. When we reference num the program will retrieve the current value of num from the location 1000. When we execute the program again num may be stored in some other location, say 6666. The programmer need not bother about this since for each execution of the program the operating system stores a constant or variable in a chosen location and remembers the location till the completion of the program execution. Once the program execution is over, the computer will not remember where a particular constant or variable was stored.

## Declarations of Variables

A variable should be declared before the code that uses the variable. The first version of the standard on C language, C89 required that all variables with block scope declared at the start of the block. C99 stipulates that a variable can be declared anywhere in a block prior to its use in the program. C99 and the latest C11 standard permit declaration of variables anywhere before their first use, even if those declarations appear after other executable code in a block. The following example confirms this point.

```c
//Example E3x3
#include<stdio.h>
int main()
{
    int m = 10;
    printf("The value of m is %d\n", m);
    int n = 20;
    printf("The value of n is %d", n);
}
```

Note that we have used C++ type comments. Note also that the declaration and definition of n is not in the top of the block as was required in C89.

![](img/87f4be1ee3faa964aa0d76e3921b5da8_68_0.png)

## Constants or Literals

A literal or a constant is a sequence of characters (digits, letters and other characters) that represents constant values.

- integer constant
- character constant
- real constant
- enumeration constant

We will discuss the enumeration constant later. The first three types are, however, detailed below:

### Integer Constants

We have already discussed the following types of integers:

- short
- unsigned short
