The way a pointer can be incremented, it can be decremented as well, to point to earlier locations. Thus, the following operations can be performed on a pointer:

+   (a) Addition of a number to a pointer. For example,

```
int i = 4, *j, *k;
j = &i;
j = j + 1;
j = j + 9;
k = j + 3;
```

+   (b) Subtraction of a number from a pointer. For example,

```
int i = 4, *j, *k;
j = &i;
j = j - 2;
j = j - 5;
k = j - 6;
```

+   (c) Subtraction of one pointer from another.

One pointer variable can be subtracted from another provided both variables point to elements of the same array. The resulting value indicates the number of elements separating the corresponding array elements. This is illustrated in the following program:

```
# include <stdio.h>
int main( )
{
    int arr[ ] = { 10, 20, 30, 45, 67, 56, 74 } ;
    int *i, *j ;
    i = &arr[ 1 ] ;
    j = &arr[ 5 ] ;
    printf ( "%d %d\n", j - i, *j - *i ) ;
    return 0 ;
}
```

Here i and j have been declared as integer pointers holding addresses of first and fifth element of the array, respectively.