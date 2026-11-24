```
// Working with Literal Number Objects

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSNumber        *myNumber, *floatNumber, *intNumber;
        NSInteger       myInt;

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