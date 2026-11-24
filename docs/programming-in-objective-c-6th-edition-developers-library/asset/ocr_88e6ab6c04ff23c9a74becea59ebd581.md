whether the value of a variable x is not less than the value of a variable y, such as in
! ( x < y )
the parentheses are required to ensure proper evaluation of the expression. Of course, you could have
equivalently expressed the previous statement as follows:
x >= y

A couple of built-in features in Objective-C make working with Boolean variables a little easier. One
is the special type BOOL, which can be used to declare variables that will contain either a true or a
false value. The other is the built-in values YES and NO. Using these predefined values in your
programs can make them easier to write and read. Take a look at Program 6.10A, rewritten to take
advantage of these features.

# Note

The type BOOL is really added by a mechanism known as the preprocessor.

# Program 6.10A

![](bbox=[0.0, 0.375, 1.0, 0.405])

```
// Program to generate a table of prime numbers
// second version using BOOL type and predefined values

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int     p, d;
        BOOL    isPrime;

        for ( p = 2;  p <= 50;  ++p ) {
            isPrime =  YES;

            for ( d = 2;  d < p;  ++d )
                if ( p % d == 0 )
                    isPrime =  NO;

            if ( isPrime == YES )
                NSLog (@"%i ", p);
        }

        return 0;
    }
}
```

# Program 6.10A Output

2
3
5