```
if (( s1 == s3 ) && ( s3 != s2 ))
    printf( "Isosceles triangle\n" );
if ( s1 == s2 && s2 == s3 )
    printf( "Equilateral triangle\n" );
a = ( s1 * s1 ) == ( s2 * s2 ) + ( s3 * s3 );
b = ( s2 * s2 ) == ( s1 * s1 ) + ( s3 * s3 );
c = ( s3 * s3 ) == ( s1 * s1 ) + ( s2 * s2 );
if ( a || b || c )
    printf( "Right-angled triangle\n" );
return 0;
}
```

(b) In digital world colors are specified in Red-Green-Blue (RGB) format, with values of R, G, B varying on an integer scale from 0 to 255. In print publishing the colors are mentioned in Cyan-Magenta-Yellow-Black (CMYK) format, with values of C, M, Y, and K varying on a real scale from 0.0 to 1.0. Write a program that converts RGB color to CMYK color as per the following formulae:

White = Max(Red / 255, Green / 255, Blue / 255)

Cyan = \left( \frac{White - Red / 255}{White} \right)

Magenta = \left( \frac{White - Green / 255}{White} \right)

Yellow = \left( \frac{White - Blue / 255}{White} \right)

Black = 1 - White

Note that if the RGB values are all 0, then the CMY values are all 0 and the K value is 1.

Program:

```
/* Color conversion from RGB to CMYK format */
/* include <stdio.h>
int main( )
{
```