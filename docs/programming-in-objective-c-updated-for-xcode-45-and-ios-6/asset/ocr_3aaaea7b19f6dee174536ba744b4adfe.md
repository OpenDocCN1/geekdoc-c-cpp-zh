By enclosing an element number in a pair of brackets, specific array elements can be initialized in any order. For example

```
int x = 1233;
int a[] = { [9] = x + 1, [2] = 3, [1] = 2, [0] = 1 };
```

defines a 10-element array called a (based on the highest index into the array) and initializes the last element to the value of x + 1 (1234) and the first three elements to 1, 2, and 3, respectively.

# Variable-Length Arrays

Inside a function, method, or block, you can dimension an array using an expression containing variables. In that case, the size is calculated at runtime. For example, the function

```
int makeVals (int n)
{
    int valArray[n];
    ...
}
```

defines an automatic array called valArray with a size of n elements, where n is evaluated at runtime and can vary between function calls.Variable-length arrays cannot be initialized.

# Multidimensional Arrays

The general format for declaring a multidimensional array follows:

```
type name[d1][d2]...[dn] = initializationList;
```

The array name is defined to contain d1 x d2 x...x dn elements of the specified type.

For example

```
int three_d [5] [2] [20];
```

defines a three-dimensional array three_d containing 200 integers.

A particular element is referenced from a multidimensional array by enclosing the desired subscript for each dimension in its own set of brackets. For example, the statement

```
three_d [4] [0] [5] = 100;
```

stores 100 into the indicated element of the array three_d.

Multidimensional arrays can be initialized in the same manner as one-dimensional arrays. Nested pairs of braces can be used to control the assignment of values to the elements in the array.

The following declares matrix to be a two-dimensional array containing four rows and three columns:

```
int matrix[4][3] =
{
    { 1, 2, 3 },
    { 4, 5, 6 },
    { 7, 8, 9 },
};
```