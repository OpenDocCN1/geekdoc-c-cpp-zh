# Summary

+   (a) It is possible to construct multidimensional arrays.
+   (b) A 2-D array is a collection of several 1-D arrays.
+   (c) A 3-D array is a collection of several 2-D arrays.
+   (d) All elements of a 2-D or a 3-D array are internally accessed using pointers.

# Exercise

[A] What will be the output of the following programs:

```
(a) # include <stdio.h>
int main( )
{
    int n[ 3 ][ 3 ] = {
        2, 4, 3,
        6, 8, 5,
        3, 5, 1
    };
    printf( "%d %d %d\n", *n, n[ 3 ][ 3 ], n[ 2 ][ 2 ] ) ;
    return 0 ;
}
```

```
(b) # include <stdio.h>
int main( )
{
    int n[ 3 ][ 3 ] = {
        2, 4, 3,
        6, 8, 5,
        3, 5, 1
    };
    int i, *ptr ;
    ptr = n ;
    for ( i = 0 ; i <= 8 ; i++ )
        printf( "%d\n", *( ptr + i ) ) ;
    return 0 ;
}
```

```
(c) # include <stdio.h>
int main( )
```