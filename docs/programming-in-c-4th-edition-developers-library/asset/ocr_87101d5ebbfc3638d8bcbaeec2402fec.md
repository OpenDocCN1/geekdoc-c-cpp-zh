will always equal the value of `a`, assuming of course that `a` and `b` are both integer values. In fact, the modulus operator `%` is defined to work only with integer values.

As far as precedence is concerned, the modulus operator has equal precedence to the multiplication and division operators. This implies, of course, that an expression such as

```
table + value % TABLE_SIZE
```

will be evaluated as

```
table + (value % TABLE_SIZE)
```

# # Integer and Floating-Point Conversions

To effectively develop C programs, you must understand the rules used for the implicit conversion of floating-point and integer values in C. Program 3.5 demonstrates some of the simple conversions between numeric data types. You should note that some compilers might give warning messages to alert you of the fact that conversions are being performed.

Program 3.5 Converting Between Integers and Floats

Click here to view code image

```
// Basic conversions in C

#include <stdio.h>

int main (void)
{
    float   f1 = 123.125, f2;
    int     i1, i2 = -150;
    char    c = 'a';

    i1 = f1;        // floating to integer
    conversion
    printf ("%f assigned to an int produces %i\n", f1,
            i1);

    f1 = i2;        // integer to floating
    conversion
    printf ("%i assigned to a float produces %f\n", i2,
            f1);

    f1 = i2 / 100;      // integer divided by integer
    printf ("%i divided by 100 produces %f\n", i2, f1);

    f2 = i2 / 100.0;    // integer divided by a
```