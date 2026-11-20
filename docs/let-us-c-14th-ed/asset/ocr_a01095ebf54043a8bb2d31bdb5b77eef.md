```
#include <stdio.h>
int main()
{
    union a
    {
        short int i;
        char ch[ 2 ];
    };
    union a key ;
    key.i = 512 ;
    printf ( "key.i = %d\n", key.i ) ;
    printf ( "key.ch[ 0 ] = %d\n", key.ch[ 0 ] ) ;
    printf ( "key.ch[ 1 ] = %d\n", key.ch[ 1 ] ) ;
    key.ch[ 0 ] = 50 ;   /* assign a new value to key.ch[ 0 ] */
    printf ( "key.i = %d\n", key.i ) ;
    printf ( "key.ch[ 0 ] = %d\n", key.ch[ 0 ] ) ;
    printf ( "key.ch[ 1 ] = %d\n", key.ch[ 1 ] ) ;
    return 0 ;
}
```

And here is the output...

```
key.i = 512
key.ch[ 0 ] = 0
key.ch[ 1 ] = 2
key.i = 562
key.ch[ 0 ] = 50
key.ch[ 1 ] = 2
```

Before we move on to the next section, let us reiterate that a union provides a way to look at the same data in several different ways. For example, there can exist a union as shown below.

```
union b
{
    double d ;
    float f[ 2 ] ;
    short int i[ 4 ] ;
    char ch[ 8 ] ;
}
```