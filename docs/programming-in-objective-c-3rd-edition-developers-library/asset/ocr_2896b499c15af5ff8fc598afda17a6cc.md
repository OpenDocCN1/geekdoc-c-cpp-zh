```
Program 13.6 Output
Programming is fun.
```

Program 13.7 is Program 13.4 rewritten to use a block instead of a function.A block can be defined globally or locally. In this case, we'll define our block outside of main, making it external and global in scope.

# Program 13.7

```
#import <Foundation/Foundation.h>

// Block to calculate the nth triangular number
void (^calculateTriangularNumber) (int) =
    ^(int n) {
        int i, triangularNumber = 0;

        for ( i = 1; i <= n; ++i )
            triangularNumber += i;

        NSLog (@"Triangular number %i is %i.", n, triangularNumber);
    };

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    calculateTriangularNumber (10);
    calculateTriangularNumber (20);
    calculateTriangularNumber (50);

    [pool drain];

    return 0;
}
```

# Program 13.7 Output

```
Triangular number 10 is 55
Triangular number 20 is 210
Triangular number 50 is 1275
```

Compare the syntax of the function in Program 13.4 to the block defined in Program 13.7. The block pointer variable calculateTriangularNumber is defined to take an int argument and returns no value.

As noted at the start of this section, a block can return a value. Here's the gcd function of Program 13.5 rewritten in block form: