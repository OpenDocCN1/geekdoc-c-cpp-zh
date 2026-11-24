The new setTo:over: method simply assigns its two integer arguments, n and d, to the corresponding instance variables for the fraction, numerator, and denominator.

Here's a test program to try your new method.

# Program 7.2 Test File: main.m

Click here to view code image

```
#import "Fraction.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *aFraction = [[Fraction alloc] init];

        [aFraction setTo: 100 over: 200];
        [aFraction print];

        [aFraction setTo: 1 over: 3];
        [aFraction print];
    }

    return 0;
}
```

# Program 7.2 Output

```
100/200
1/3
```

# Methods without Argument Names

When creating the name for a method, the argument names are actually optional. For example, you can declare a method like this:

```
-(int) set: (int) n: (int) d;
```

Note that, unlike previous examples, no name is given for the second argument to the method here. This method is named set::, and the two colons mean the method takes two arguments, even though they're not all named.

To invoke the set:: method, you use the colons as argument delimiters, as shown here:

```
[aFraction set:1 :3];
```

It's not good programming style to omit argument names when writing new methods because it makes the program harder to follow and makes the purpose of the method's actual parameters less intuitive.