A one-dimensional array is declared as in

```
double a[5];
```

a two-dimensional array as in

```
double a[5][7];
```

An array can be explicitly filled during the declaration phase by specifying the number of elements, p. 125.

A string is an array of characters. Its length may be defined upon its declaration, p. 140.

A pointer is declared as following

```
double *pd;
```

The reference operator & applied to a variable returns the pointer to that variable; the indirection or dereference operator * applied to a pointer returns the value of the pointed variable. Their use is shown on p. 151.

The name of an array is a pointer to the array initial position.

The const qualifier ensures a variable cannot be changed. It is particularly useful when applied to pointers, p. 157.

In the C language a file becomes accessible to read or write operations by a pointer to FILE. A file always needs to be opened with the fopen function, p. 169. You can read from a file with the fread function and write to it with the fwrite function (Listing 6.11).

A function must be declared before it is defined, p. 178. The declaration may contain the names of the formal parameters as in

```
unsigned long long int factorial(int n);
```

or not, in

```
unsigned long long int factorial(int);
```

The definition is given in the body of the function, p. 185, as in

```
double squareSum(double a, double b) {
    return (a * a + b * b);
}
```

An array can be passed to a function only by passing the value of the pointer to the array itself, p. 190.

A function returns a value with the return statement.

The structures, struct, allow to group data that are possibly of a different