NEXTSTEP as the basis for its Mac OS X operating system. Most of the applications found today on Mac OS X, as well as a number of iPad and iPhone apps, are written in Objective-C.

Program 18.2 shows how you can define and use a Fraction class in Objective-C.

# Program 18.2 Working with Fractions in Objective-C

Click here to view code image

```
// Program to work with fractions - Objective-C version

#import <stdio.h>
#import <objc/Object.h>

//----- @interface section -----

@interface Fraction: Object
{
    int      numerator;
    int      denominator;
}
- (void) setNumerator: (int) n;
- (void) setDenominator: (int) d;
- (void) print;

@end

//----- @implementation section -----

@implementation Fraction;

// getters
- (int) numerator
{
    return numerator;
}

- (int) denominator
{
    return denominator;
}

// setters
- (void) setNumerator: (int) num
{

```