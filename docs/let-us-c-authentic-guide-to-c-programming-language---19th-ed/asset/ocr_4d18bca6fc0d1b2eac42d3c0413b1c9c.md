```
return 0;
}
(h) # include <stdio.h>
int main()
{
int n = 9;
( n == 9 ? printf ( "Correct\n" ) : printf ( "Wrong\n" ) ) ;
return 0;
}
```

# [D] Attempt the following questions:

+   (a) If the lengths of three sides of a triangle are entered through the keyboard, write a program to check whether the triangle is an isosceles, an equilateral, a scalene or a right angled triangle.

+   (b) In digital world colors are specified in Red-Green-Blue (RGB) format, with values of R, G, B vary on an integer scale from 0 to 255. In print publishing the colors are mentioned in Cyan-Magenta-Yellow-Black (CMYK) format, with values of C, M, Y, and K varying on a real scale from 0.0 to 1.0. Write a program that converts RGB color to CMYK color as per the following formulae:
+   White = Max(Red / 255, Green / 255, Blue / 255)
+   Cyan = ((White - Red / 255) / White)
+   Magenta = ((White - Green / 255) / White)
+   Yellow = ((White - Blue / 255) / White)
+   Black = 1 - White
+   Note that if the RGB values are all 0, then the CMY values are all 0 and the K value is 1.

+   (c) A certain grade of steel is graded according to the following conditions:
+   (i) Hardness must be greater than 50
+   (ii) Carbon content must be less than 0.7
+   (iii) Tensile strength must be greater than 5600