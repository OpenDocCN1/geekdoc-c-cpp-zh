To see how include files are used in an actual program example, type the six #define statements given previously into a file called metric.h. Then type and run Program 12.1 in the normal manner.

# Program 12.1

```
/* Illustrate the use of the #import statement
   Note: This program assumes that definitions are
   set up in a file called metric.h */
/*
#import <Foundation/Foundation.h>
#import "metric.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    float liters, gallons;

    NSLog (@"*** Liters to Gallons ***");
    NSLog (@"Enter the number of liters:");
    scanf (@"%f", &liters);

    gallons = liters * QUARTS_PER_LITER / 4.0;
    NSLog (@"%g liters = %g gallons", liters, gallons);

    [pool drain];
    return 0;
}
```

# Program 12.1 Output

```
*** Liters to Gallons ***
Enter the number of liters:
55.75
55.75 liters = 14.7319 gallons.
```

Program 12.1 is rather simple because it shows only a single defined value (QUARTS_PER_LITER) being referenced from the include file metric.h. Nevertheless, the point is well made: After the definitions have been entered into metric.h, they can be used in any program that uses an appropriate #import statement.

One of the nicest things about the import file capability is that it enables you to centralize your definitions, thus ensuring that all programs reference the same value. Furthermore, errors discovered in one of the values contained in the include file need be corrected in only that one spot, thus eliminating the need to correct every program that uses the value. Any program that referenced the incorrect value would simply have to be recompiled and would not have to be edited.