```
int main()
{
    int k = 35, z ;
    z = check ( k ) ;
    printf ( "%d\n", z ) ;
    return 0 ;
}
void check ( m )
{
    int m ;
    if ( m > 40 )
        return ( 1 ) ;
    else
        return ( 0 ) ;
}
```

```
(c) # include <stdio.h>
void function ( int * ) ;
int main()
{
    int i = 35, *z ;
    z = function ( &i ) ;
    printf ( "%d\n", z ) ;
    return 0 ;
}
void function ( int *m )
{
    return ( *m + 2 ) ;
}
```

# [C] Attempt the following questions:

+   (a) Given three variables x, y, z write a function to circularly shift their values to right. In other words if x = 5, y = 8, z = 10, after circular shift y = 5, z = 8, x = 10. Call the function with variables a, b, c to circularly shift values.

+   (b) If the lengths of the sides of a triangle are denoted by a, b, and c, then area of triangle is given by

area = \sqrt{S(S-a)(S-b)(S-c)}