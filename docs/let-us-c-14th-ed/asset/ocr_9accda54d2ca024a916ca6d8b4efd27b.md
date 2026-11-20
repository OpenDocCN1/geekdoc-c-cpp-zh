The output of the above program would be...

```
Decimal 225 is same as binary 11100001
225 left shift 0 gives 11100001
225 left shift 1 gives 11000010
225 left shift 2 gives 10000100
225 left shift 3 gives 00001000
```

# Utility of Left Shift Operator

The left shift operator is often used to create a number with a particular bit in it set to 1. For example, we can create a number with its 3<sup>rd</sup> bit set to 1. The following program shows how this can be achieved:

```
# include <stdio.h>
int main( )
{
    unsigned char a ;
    a = 1 << 3 ;
    printf( "%a = %02x", a ) ;
    return 0 ;
}
```

Binary value of 1 is 00000001. On left-shifting this by 3 we get 00001000. Thus we are able to create a value with its 3<sup>rd</sup> bit set to 1. Some operations are required quite often while writing programs that interact with hardware or while building embedded systems. Hence it is often done using a macro as shown below.

```
# define _BV(x) ( 1 << x )
# include <stdio.h>
int main( )
{
    unsigned char a ;
    a = _BV(3) ;
    printf( "%a = %02x", a ) ;
    return 0 ;
}
```