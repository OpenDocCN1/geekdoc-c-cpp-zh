calculation from the starting address of the array. In the case of multidimensional arrays, allocation is still linear, and a decision must be made about which index to use first in the allocation scheme. If x is defined (in Ada) as follows:

x: array (1..10,-10..10) of integer;
then x can be stored as x[1-10], x[1-9], x[1-8],..., x[1,10], x[2-10], x[2-9],
and so on (row-major form) or as x[1-10], x[2-10], x[3-10],..., x[10-10],
x[1-9], x[2-9], and so on (column-major form). Note that if the indices can be supplied separately (from left to right), as in the C declaration.

```
int x[10][20];
```

then row-major form must be used. Only if all indices must be specified together can column-major form be used (in FORTRAN this is the case, and column-major form is generally used).

Multidimensional arrays have a further quirk in C/C++ because of the fact that the size of the array is not part of the array and is not passed to functions (see the previous array_max function in C). If a parameter is a multidimensional array, then the size of all the dimensions except the first must be specified in the parameter declaration:

```
int array_max (int a[][20] , int size)
/* size of second dimension required ! */
```

The reason is that, using row-major form, the compiler must be able to compute the distance in memory between a[i] and a[i+1], and this is only possible if the size of subsequent dimensions is known at compile time. This is not an issue in Java or Ada, since the size of an array is carried with an array value dynamically.

Functional languages usually do not supply an array type, since arrays are specifically designed for imperative rather than functional programming. Some functional languages have imperative constructs, though, and those that do often supply some sort of array mechanism. Scheme has, for example, a **vector** type, and some versions of ML have an array module. Typically, functional languages use the **list** in place of the array, as discussed in Chapter 3.

General function and procedure types can also be created in some languages. For example, in C we can define a function type from integers to integers as follows:

```
typedef int (*IntFunction)(int);
```

and we can use this type to define either variables or parameters:

```
int square(int x) { return x*x; }
IntFunction f = square;
int evaluate(IntFunction g, int value)
{ return g(value); }
...
printf("%d\n", evaluate(f,3)); /* prints 9 */
```