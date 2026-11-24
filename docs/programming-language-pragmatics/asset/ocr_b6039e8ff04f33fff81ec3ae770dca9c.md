In Fortran:

```
character, dimension (1:26) :: upper
character (26) upper        ! shorthand notation
```

In C, the lower bound of an index range is always zero: the indices of an n-element array are 0 ... n - 1. In Fortran, the lower bound of the index range is one by default. Fortran 90 allows a different lower bound to be specified if desired, using the notation shown in the first of the two declarations above.

Many Algol descendants use an array constructor instead. In Ada, for example, one might say

```
upper : array (character range 'a'..'z') of character;
```

# EXAMPLE 8.14 Multidimensional arrays

Most languages make it easy to declare multidimensional arrays:

```
mat : array (1..10, 1..10) of long_float;  -- Ada
real, dimension (10,10) :: mat            ! Fortran
```

In some languages, one can also declare a multidimensional array by using the array constructor more than once in the same declaration. In Modula-3, for example,

```
VAR mat : ARRAY [1..10], [1..10] OF REAL;
```

is syntactic sugar for

```
VAR mat : ARRAY [1..10] OF ARRAY [1..10] OF REAL;
```

and mat [3, 4] is syntactic sugar for mat [3] [4].

# EXAMPLE 8.15 Multidimensional vs built-up arrays

In Ada, by contrast,

```
mat1 : array (1..10, 1..10) of long_float;
```

is not the same as

```
type vector is array (integer range <>) of long_float;
type matrix is array (integer range <>) of vector (1..10);
mat2 : matrix (1..10);
```

Variable mat1 is a two-dimensional array; mat2 is an array of one-dimensional arrays. With the former declaration, we can access individual real numbers as mat1(3, 4); with the latter we must say mat2(3)(4). The two-dimensional array is arguably more elegant, but the array of arrays supports additional operations: it allows us to name the rows of mat2 individually (mat2(3) is a 10-element, single-dimensional array), and it allows us to take slices, as discussed