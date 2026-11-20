| | column no. 0 | column no. 1 |
|---|---|---|
| row no. 0 | 1234 | 56 |
| row no. 1 | 1212 | 33 |
| row no. 2 | 1434 | 80 |
| row no. 3 | 1312 | 78 |

Figure 14.1

# Initializing a 2-D Array

How do we initialize a 2-D array? As simple as this...

```
int stud[ 4 ][ 2 ] = {
 { 1234, 56 }, { 1212, 33 }, { 1434, 80 }, { 1312, 78 }
};
```

or even this would work...

```
int stud[ ][ 2 ] = { 1234, 56, 1212, 33, 1434, 80, 1312, 78 };
```

of course, with a corresponding loss in readability.

While initializing a 2-D array, it is necessary to mention the second (column) dimension, whereas the first dimension (row) is optional. Thus the following declarations are perfectly acceptable,

```
int arr[ 2 ][ 3 ] = { 12, 34, 23, 45, 56, 45 };
```

```
int arr[ ][ 3 ] = { 12, 34, 23, 45, 56, 45 };
```

whereas,

```
int arr[ 2 ][ ] = { 12, 34, 23, 45, 56, 45 };
```

```
int arr[ ][ ] = { 12, 34, 23, 45, 56, 45 };
```

would never work.

# Memory Map of a 2-D Array

The array arrangement shown in Figure 14.1 is only conceptually true. This is because memory doesn't contain rows and columns. In memory,