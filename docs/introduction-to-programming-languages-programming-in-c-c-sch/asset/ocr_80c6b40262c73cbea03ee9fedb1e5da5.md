```
//int d1[2] = {15, 14, 18}; // incorrect: not enough places
//int e[]; // incorrect: no length indication
a[0] = 20; // array index always starts from 0
a[1] = 30;
a[2] = 90;
sa = sizeof(a); // number of bytes used by a is 12
sb = sizeof(b); // number of bytes used by b is 16
sc = sizeof(c); // number of bytes used by c is 8
sd = sizeof(d); // number of bytes used by d is 20
printf("sa = %d\t sb = %d\t sc = %d\t sd = %d\n", sa, sb, sc, sd);
printf("d0 = %d\t d1 = %d\t d2 = %d\t d3 = %d\t d4 = %d\n", d[0], d[1], d[2], d[3], d[4]));
```

The output of the program is

```
sa = 12 sb = 16 sc = 8 sd = 20
d0 = 15 d1 = 14 d2 = 18 d3 = 0 d4 = 0
```

The first four lines of comments explain the different ways of declaration. The two incorrect declarations are commented out so that the program can be compiled and executed.

In the program, the system function sizeof returns the number of bytes (a byte = 8 bits) of the variable. The program is compiled on a 32-bit PC, an integer type variable takes 32 bits (4 bytes). If you compile the same program on a different machine (e.g., a 16-bit or 64-bit machine), the sizeof function will return different integer sizes. In Table 2.2, the minimum integer size given is 16 bits (2 bytes). When you write C/C++ programs, you need to handle the word length of the machine on which your program runs. You can use the sizeof function to find the word length of your computer and use the sizeof function to make your program independent of the word length. More uses of the sizeof function will be seen later in the text.

In Java, array declaration is different: We can declare an array without indicating its size and later give the size when we create the array object during the execution. This way of memory allocation is called dynamic memory allocation. The array declaration we discussed in this section is based on the static memory allocation by the compiler. However, C/C++ will provide the dynamic memory allocation mechanism for array and other structured data types. This will be discussed in conjunction with the pointer type.

We can define an array of int, char, and float, etc. Can we have an array of arrays? The answer is yes. C and C++ use array of arrays to represent multidimensional arrays. Array of arrays are declared and initialized like this:

```
char mac[5][7];
int mai[2][3] = {{4, 2, 3}, {7, 8, 9}};
```

Conceptually, array mai is stored in a matrix of 2 by 3, and its elements are accessed using the array name and the two indices mai[i][j]. Structurally, array mai is stored in a block of consecutive memory locations like this:

| 4 | 2 | 3 | 7 | 8 | 9 |
|---|---|---|---|---|---|

The following program illustrates the use of multidimensional arrays. Please note that maxrow and maxcolumn are defined as macros. The compiler would not accept the declaration of the maze[maxrow][maxcolumn+1] if they were defined as constant variables by using “const.”