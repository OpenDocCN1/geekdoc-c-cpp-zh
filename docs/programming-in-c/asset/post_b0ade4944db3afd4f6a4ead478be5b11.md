
## 2. Give descriptive answers for the following questions.

- (a) Explain what a type modifier is.
- (b) What are the modifier versions of int & float?
- (c) Where is the need for type conversion?

(d) Write a matrix for type conversion for two operands involving the following data types:

```
char
int
long int
float
double
long double
```

[Hint: This will be a matrix with 3 columns i.e. for data types of operand 1, operand 2 and result. The rows will be combinations of the data types selected two at a time.]

- (e) What is the rule of type conversion in an assignment statement?
- (f) Explain the following:
  - (i) static variables (ii) auto variables
  - (iii) register variables (iv) extern variables

- (g) What will be the initial values for the four storage classes of variables, if they are not assigned explicitly?
- (h) Explain the differences between static and auto variables.
- (i) What are the scope rules for the four storage classes?
- (j) How long is the life of various data types?
- (k) Explain bit-wise operators and their functions.
- (l) Explain the functioning of bit-wise assignment operators.
- (m) Explain the difference between logical and bit-wise operators.
- (n) Explain typecasting with an example.
- (o) What is the advantage of the comma in the declaration of data types.
- (p) How can commas be used to expand the for loop. Give an example.

## 3. What will be the data type of the result in the following operations given that int i; float f; char c; double d; long l; long double ld;

- (a) l + f (b) f + c
- (c) c + d (d) d + 1
- (e) l + ld (f) f + ld
- (g) d + f (h) d * l
- (i) ld / l (j) l = l - ld
- (k) l = l + c (l) ld = ld /
- (m) d = d * l (n) c = int (f / ld)
- (o) l = 50 / 3 (p) f = float (50) / 3
- (q) l = int(50 / 3) / 3.0 (r) d = 10 / 6
- (s) d = float(10) / 6 (t) f = float (3 / 2 * 8 / 5 * 6)

## 4. Find the result of the following operations on 16-bit representation of numbers:

- (a) a = -422
- (b) a = 422 << 3
- (c) a = 422 << 4
- (d) a = 422 >> 2
- (e) a = 422 >> 3
- (f) a = 422 & 346
- (g) a = 422 & 346 & 111
- (h) a = 422 | 346
- (i) a = 422 | 346 | 111
- (j) a = 422 ^ 346
- (k) a = 422 ^ 346 ^ 111
- (l) a = 244 | 422
- (m) a = 244 & 122
- (n) a = 244 ^ 422
- (o) a = 244 >> 2
- (p) a = 244 << 3
- (q) a = 244 & 0
- (r) a = 244 | 0
- (s) a = 244 | 422
- (t) a = 244 & 422

## 5. Describe the output of the following programs

(a)
```c
#include <stdio.h>
int main()
{
    auto int i = 10;
    { auto int i = 5;
        printf( "%d", i );
    }
    printf( "%d", i + 5 );
    printf( "%d", i );
}
```

(b)
```c
#include <stdio.h>
int main()
{
    int i = 1;
    void f(int i);
    f(i);
    f(i);
    f(i);
}
void f(int x)
{
    static int y = 0;
    y = x + y;
    printf( "%d\n", y );
}
```

(c)
```c
#include <stdio.h>
int main()
{
    int i = 1;
    void f(int i);
    f(i);
    f(i);
    f(i);
}
void f(int x)
{
    int y = 0;
    y = x + y;
    printf( "%d\n", y );
}
```

(d)
```c
#include <stdio.h>
int x, y;
int main()
{
 int f(int y);
 x += 10;
 y += 2;
 f(x);
 f(x);
}
int f(int a)
{
 static int x;
 printf("%d\t%d\t%d\n", a, x, y);
 x += 5;
 a += 2;
 return a;
}
```

(e)
```c
#include <stdio.h>
int main()
{
 int a[5], b[5];
 int i;
 void print(int a[5], int b[5]);
 for (i = 0; i <= 4; i++)
 {
 scanf("%d%d", &a[i], &b[i]);
 }
 print(a, b);
}
void print(int a[5], int b[5])
{
 int j = 0;
 int andf[5], orf[5], exor[5];
 for (j = 0; j <= 4; j++)
 {
 andf[j] = a[j] & b[j];
 orf[j] = a[j] | b[j];
 exor[j] = a[j] ^ b[j];
 printf("a=%x b=%x and=%x or=%x exor=%x", a[j], b[j], andf[j], orf[j], exor[j]);
 }
}
```

## 6. Write a program to multiply a number by 2 or 4 depending on the user's choice.
## 7. Write a program to divide a number by 4 or 8 depending on the user's choice.
## 8. Write a program to shift a number by 4 bits by storing the shifted bits to another number. The program should print out the values of the number and the number formed by shifted bits, in decimal and binary forms.
## 9. Write a program to complement the bits starting from m and ending at s, of a given number and print the value of the manipulated number in binary, octal and hexadecimal form.
## 10. Hint: a program for binary addition with carry of 8 bit numbers.
- Hint: sum = a ^ b
- Hint: Carry = a & b
- Hint: At every bit position, add the corresponding bits of a, b and carry from the addition of previous bit.

## CHAPTER 12 Pointers

### Chapter Objectives

In this chapter we will learn the following:

- Pointer is variable too
- Pointer arithmetic
- Function 'call by reference'
- Function 'return by reference'
- Arrays and pointers
- Pointer notation for multi-dimensional arrays
- Pointers & strings
- Library functions for testing characters
- Dynamic allocation of memory
- Array of pointers
- Command line arguments – argc and argv

Pointer is one of the unique concepts of C since it facilitates direct access to the hardware and results in compact coding. It also facilitates returning more than one value from a function. Pointers are closely associated with memory addressing. We know that constants and variables are stored in memory, and that each location in memory has an address just as a person has an address. The memory locations are available in groups of 8 bits or a byte. Each byte in memory has an address. Therefore, each location has an address and stores a value. The value stored can correspond to any data type such as float or char or int and their type modifiers. However, the addresses themselves will be of type integers. All these data types are stored in terms of 1s and 0s. We will not go into further details of storage except to state that each memory location stores a value and has an address. The memory locations are arranged in increasing order of addresses, starting from 0000, and increases one by one. We may have the address of the last location as FFFF. What does F denote? The addresses are denoted in terms of hexadecimal numbers. We can calculate the decimal equivalent of this and find the decimal address of the last location. The storage capacity varies from machine to machine.

The & operator has been used to denote the address of the variable in the scanf function. If var is the name of a data type, &var denotes the address of the location where it is stored. Whenever a data type is declared, a memory location needs to be allocated depending on the data type. The allocation of memory space takes place at the time of execution of the program, and therefore the address of a variable may be different at different times of execution, since the computer allots it at random depending upon the availability of memory locations. However, memory locations for each data type will be contiguous so as to make easy handling. For instance, a double needs 8 bytes of storage and therefore all the 8 bytes will be stored continuously or contiguously. Each byte of the value of the variable will be stored one after the other in continuous locations.

For instance, the following is declared:

```
float f1 = 100.52;
```

Here f1 is the name of the variable. Its value is 100.52. This number will be stored in 4 bytes in the memory in sequentially numbered storage locations. When we print the value of the address of a variable, it will always print the starting address. If the starting address and the data type are known it is easy to find out the locations which are occupied by the variable. For instance, if the starting address of the float f1 is 0011, then the variable will occupy up to memory location 0014. However, if we print the address of f1, i.e., &f1, we will get 0011.

A similar concept can be extended to a string. A string is an array of characters, with each character occupying a byte of memory. If Peter is stored in string w, and if w[0], i.e., p is stored in location 0020, then 'e' will be stored in 0021, 't' in 0022 and so on. Every element of an array will also be stored contiguously. The formula for finding out the location of an element or address of pth element in an array is given below:

address of pth element = starting address of array + p * (storage space for the data type)

### Example 1

If an integer array ia is stored from location 992 onwards, find out the location of the 10th element.

Address of 10th element = 992 + 10 * 4 = 1032. It is the starting point. However, the second byte of the integer will be stored in location 1033.

Note: The 10th element will have the subscript 9, since the 1st element has the subscript 0.

Note: We know that int data type is allocated 2 bytes in some systems and 4 bytes in some systems. For the sake of simplicity we assume that int occupies 2 bytes in this chapter.

### Example 2

If the 10th element of a long double is stored from location 2000 onwards, find the location of the 15th element and the first element assuming that long double occupies 10 bytes.

The 1st element will be stored at location 2000 - 10 * 10 = 1900.

The 15th element will be stored at 1900 + 15 * 10 = 2050.
