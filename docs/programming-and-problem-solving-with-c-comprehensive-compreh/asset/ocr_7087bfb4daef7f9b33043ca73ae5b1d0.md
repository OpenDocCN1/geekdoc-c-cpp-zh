accessed by an integer ranging from 0 through 8. Each component is accessed by a row–column pair—for example, 0, 5.

A two-dimensional array is declared in exactly the same way as a one-dimensional array, except that sizes must be specified for both of the two dimensions. Here is the syntax template for declaring an array with more than one dimension:

# ArrayDeclaration

```
DataType ArrayName [ ConstIntExpression ] [ ConstIntExpression ] ...;
```

The following example declares **alpha** to be a two-dimensional array, all of whose components are **float** values. The declaration creates the array that is pictured in Figure 11.9.

```
const int NUM_ROWS = 100;
const int NUM_COLS = 9;
:
float alpha[NUM_ROWS][NUM_COLS];
```

To access an individual component of the **alpha** array, two expressions (one for each dimension) are used to specify its position. Each expression appears in its own pair of brackets next to the name of the array:

```
alpha[0][5] = 36.4;
```

The syntax template for accessing an array component is

# ArrayComponentAccess

```
ArrayName [ IndexExpression ] [ IndexExpression ] ...
```

As with one-dimensional arrays, each index expression must result in an