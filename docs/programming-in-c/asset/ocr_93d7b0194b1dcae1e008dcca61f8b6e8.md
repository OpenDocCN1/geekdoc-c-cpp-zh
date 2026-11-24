array will be stored in consecutive memory locations. Since an integer of type short needs two bytes for storage and if the memory is organized and addressed in terms of bytes, the following allocation would be carried out for emp_age elements.

```
emp_age [0]    1000
emp_age [1]    1002
emp_age [2]    1004
```

If emp_age [0] is stored at the location with address 1000, emp_age [1] will be at 1002. It is enough for us to indicate the starting address to find the address of any of the elements of the array. The emp_age [2] will be stored at 1004. The formula for finding the address of element emp_age [n] = starting address + n * 2.

If emp_age had been defined as a float variable and if emp_age [0] starts at the location 1000, then emp_age [10] would be found at location 1040. The formula is: address of nth element = starting address + n * (size of variable). The important point to be noted is that if the starting address is known and the type of variable is known, the exact location where an element of the array is stored can be computed. An array has to contain elements of the same type. A float array cannot have integers or characters.

We must always specify the array size. We would normally expect to get an error message if the array size is exceeded; but, this does not happen in C language. In the above example, if we try to read the value of emp_age [50] nothing will happen. No error message will be printed. Therefore, it is the responsibility of the programmer not to exceed the array size. Since we have a single subscript, the arrays declared so far are known as one-dimensional arrays.

```
Examples of one-dimensional arrays are given below:
int    emp_age[100];    /* no space between variable name & dimension */
float  mark[100];
char   name[25];        /* name contains 25 characters */
```

# ARRAY INITIALISATION

If the array elements are known beforehand, they can be declared right at the beginning. If the employees' ages are known beforehand, they can be declared as:

```
int emp_age [5] = {40, 32, 45, 22, 27};
```

The data elements are written within braces separated by commas. In this case, when data elements are declared, there is no need to declare the size; we can write:

```
int emp_age [] = { 40, 32, 45, 22, 27 };
```

The latter is advantageous. If the size is not declared, the compiler will count the number of elements and automatically allot the size. On the other hand, if we specify the size and give lesser number of elements, then the compiler will assume the other elements to be zero.

For instance, if we declare

```
int Marks [ 5 ] = { 100, 70, 80 } ;
In this case,  Marks [0]   =   100
                   Marks [1]   =   70
```