```
/* Accessing array elements in different ways */
#include <stdio.h>
int main( )
{
    int num[ ] = { 24, 34, 12, 44, 56, 17 } ;
    int i ;
    for ( i = 0 ; i <= 5 ; i++ )
    {
        printf ( "address = %u ", &num[i] ) ;
        printf ( "element = %d %d ", num[i] , *( num + i ) ) ;
        printf ( "%d %d\n", *( i + num ), i[ num ] ) ;
    }
    return 0 ;
}
```

The output of this program would be:

```
address = 65512 element = 24 24 24
address = 65516 element = 34 34 34 34
address = 65520 element = 12 12 12 12
address = 65524 element = 44 44 44 44
address = 65528 element = 56 56 56 56
address = 65532 element = 17 17 17 17
```

# Summary

+   (a) An array is similar to an ordinary variable except that it can store multiple elements of similar type.
+   (b) Compiler doesn't perform bounds checking on an array.
+   (c) The array variable acts as a pointer to the zeroth element of the array. In a 1-D array, zeroth element is a single value, whereas, in a 2-D array this element is a 1-D array.
+   (d) On incrementing a pointer it points to the next location of its type.
+   (e) Array elements are stored in contiguous memory locations and so they can be accessed using pointers.
+   (f) Only limited arithmetic can be done on pointers.