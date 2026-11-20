As with integers, signed is default. So signed char is same as char and has a range from -128 to +127. Likewise, an unsigned char has a range from 0 to 255.

Note that while assigning a value to an integer or a char, if it exceeds the upper bound, then the appropriate value from negative side of the range gets assigned. Likewise, if the lower bound is exceeded, then the value from the positive side of the range gets assigned. The following program illustrates this:

```
# include <stdio.h>
int main( )
{
    char ch = 128 ;
    char dh = -132 ;
    printf( "%hd %hd\n", ch, ch ) ;
    return 0 ;
}
```

On execution, the program produces the output -128 124. Since ch has been defined as a char, it cannot take a value bigger than +127. When we attempt to assign it a value 128, it exceeds +127 by 1. So, the first value on the negative side, i.e., -128, gets assigned to ch. Similarly, -132 exceeds -128 by 4, so 4th number from positive side, i.e., 124, gets assigned to dh. Note that to print the number stored in a signed char we should use the format specifier %hd. Similarly, to get numerical output of an unsigned char we should use %hhu.

# Reals—float, double, long double

A float occupies four bytes in memory and can range from -3.4e38 to +3.4e38. If this is insufficient, then C offers a double data type that occupies 8 bytes in memory and has a range from -1.7e308 to +1.7e308. A variable of type double can be declared as,

```
double population ;
```

If the situation demands usage of real numbers that lie even beyond the range offered by double data type, then there exists a long double that can range from -1.7e4932 to +1.7e4932. A long double occupies 10 bytes in memory.