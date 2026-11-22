data-type refers to the data type of the array elements. variable-name refers to the name of the array. [value0, value1,..., valuesize-1] are constant values of type data-type or convertible into values of data type data-type. The values (value0, value1,..., valuesize-1) are collectively called initializer-list for the array.

In short, the syntax of initializing a 1-d array can now be written as:

```
data-type variable-name[size] = {initializer-list};
```

# EXAMPLE

```
int a[5] = { 2, 5, 6, 8, 9 };
```

as a result of this, memory locations of a get filled up as follows:

| 2 | 5 | 6 | 8 | 9 |
|---|---|---|---|---|
| a[0] | a[1] | a[2] | a[3] | a[4] |

If the no. of values in initializer-list is less than the size of an array, only those many first locations of the array are assigned the values. The remaining locations are assigned zero.

# EXAMPLE

```
int a[5] = { 2, 4, 5 };
```

The size of the array a is five. initializer-list consists of only three values. As a result of this, only first three locations would get these values. The last two locations get 0 assigned to them automatically, as follows:

| 2 | 4 | 5 | 0 | 0 |
|---|---|---|---|---|
| a[0] | a[1] | a[2] | a[3] | a[4] |

If a static array is declared without initializer-list then all the locations are set to zero.

# EXAMPLE

```
static int a[5];
```

| 0 | 0 | 0 | 0 | 0 |
|---|---|---|---|---|
| a[0] | a[1] | a[2] | a[3] | a[4] |

# Program 8.2 To Illustrate Initialization of Arrays of One Dimension

```
#include <iostream.h>
int main(void)
{
int a[5] = { 4, 5, 7, 9, 2};
int b[5] = {6, 8, 5};
static int d[5];
int i;
cout << "Elements in the array a \n";
for(i = 0; i < 5; i++)
cout << "a[" << i << "] = " << a[i] << " ";
cout << "\n";
}
```