# Program 5.7

Click here to view code image

```
// Find the greatest common divisor of two nonnegative integers

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        unsigned int u, v, temp;

        NSLog (@"Please type in two nonnegative integers.");
        scanf ("%u%u", &u, &v);

        while ( v != 0 ) {
            temp = u % v;
            u = v;
            v = temp;
        }

        NSLog (@"Their greatest common divisor is %u", u);
    }

    return 0;
}
```

# Program 5.7 Output

Click here to view code image

```
Please type in two nonnegative integers.
150 35
Their greatest common divisor is 5
```

# Program 5.7A Output (Rerun)

Click here to view code image

```
Please type in two nonnegative integers.
1026 540
Their greatest common divisor is 54
```

After the two integer values have been entered and stored in the variables u and v (using the %u format characters to read in an unsigned integer value), the program enters a while loop to calculate their greatest common divisor. After the while loop is exited, the value of u, which represents the gcd of v and of the original value of u, is displayed with an appropriate message.

You will use the algorithm for finding the greatest common divisor again in Chapter 7, “More on Classes,” when you return to working with fractions. There you will use the algorithm to reduce a fraction to its simplest terms.