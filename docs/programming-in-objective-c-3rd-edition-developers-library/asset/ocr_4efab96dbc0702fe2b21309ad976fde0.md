from right to left, depending on the operator. This is known as the *associative* property of an operator.

# Program 4.2

```
// Illustrate the use of various arithmetic operators

#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int   a = 100;
    int   b = 2;
    int   c = 25;
    int   d = 4;
    int   result;

    result = a - b;     // subtraction
    NSLog (@"a - b = %i", result);

    result = b * c;     // multiplication
    NSLog (@"b * c = %i", result);

    result = a / c;     // division
    NSLog (@"a / c = %i", result);

    result = a * b + c * d;   // precedence
    NSLog (@"a * b + c * d = %i", result);

    NSLog (@"a * b + c * d = %i", a * b + c * d);

    [pool drain];
    return 0;
}
```

# Program 4.2 Output

```
a - b = 98
b * c = 50
a / c = 4
a + b * c = 150
a * b * c * d = 300
```

After declaring the integer variables a, b, c, d, and result, the program assigns the result of subtracting b from a to result and then displays its value with an appropriate NSLog call.

The next statement has the effect of multiplying the value of b by the value of c and storing the product in result:

```
result = b * c;
```

The result of the multiplication is then displayed using a NSLog call that should be familiar to you by now.