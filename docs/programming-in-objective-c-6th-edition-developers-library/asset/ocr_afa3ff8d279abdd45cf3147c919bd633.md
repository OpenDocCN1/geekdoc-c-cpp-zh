# Program 15.2

Click here to view code image

```
// Working with Literal Number Objects

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSNumber    *myNumber, *floatNumber, *intNumber;
        NSInteger   myInt;

        // integer
        intNumber = @100;
        myInt = [intNumber integerValue];
        NSLog (@"%li", (long) myInt);

        // long value
        myNumber = @0xabcdefL;
        NSLog (@"%lx", [myNumber longValue]);

        myNumber = @'X';
        NSLog (@"%c", [myNumber charValue]);

        // float value
        floatNumber = @100.0f;
        NSLog (@"%g", [floatNumber floatValue]);
    }

    return 0;
}
```

# Program 15.2 Output

```
100
abcdef
X
100
```

Program 15.2 shows number objects created from simple objects, but you could also write an expression such as the following:

Click here to view code image

```
NSNumber *center = @((start + end) / 2.0);
```

Note that you need to use parenthesis after the @ if the value that follows is an expression or a variable. You will encounter NSNumber objects again in programs throughout the remainder of this chapter. You might want to look at the documentation for the NSDecimalNumber class before moving on to the next section. That class is a subclass of NSNumber and provides methods for doing