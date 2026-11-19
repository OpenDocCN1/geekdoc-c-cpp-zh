file and database access procedures. (See Chapter 16, “Introduction to Exception- Handling Using Class,” for a brief example of a linked list.)

# 5.1 Programming with One-Dimensional Arrays

As an example of a one-dimensional array, if the array A containing ten integer elements is declared in a C++ program, the declaration would appear as

```
int A[10];
```

In C++, all arrays are of fixed size. This means that we have to declare the maximum number of elements that we expect the array to have. The array, like all variables, is known by its name when the program is compiled (at compile time), and the C++ compiler assigns the array to specific locations in the executable program’s address space. These locations remain the same throughout the executable program’s existence.

The first or beginning element of the array occupies a fixed position in the program’s executable file, and all succeeding elements occupy successive positions that are also fixed in the program’s executable file. For this reason, we do not use ordinary integer numbers to refer to the locations of the array and its elements in the program’s executable file because they would be too cumbersome. (The Help for your C++ compiler should give you the instructions for obtaining a map or list of the arrays and variables in your program and their starting positions as hard numbers in the program’s executable file.)

Instead, we use the name of the array as the symbol that stands for the location where that first element of the array is found—in the case of the array above, its address is known as A, which is known as the base address or simply the base of the array. When the name of an array is used in this way, the name of the array is also referred to as a symbolic