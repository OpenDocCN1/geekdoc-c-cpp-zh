

```
// Program to implement the sign function

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int number, sign;

        NSLog (@"Please type in a number: ");
        scanf ("%i", &number);

        if ( number < 0 )
            sign = -1;
        else if ( number == 0 )
            sign = 0;
        else      // Must be positive
            sign = 1;

        NSLog (@"Sign = %i", sign);
    }

    return 0;
}
```

```
// This program categorizes a single character
//     that is entered from the keyboard

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        char c;

        NSLog (@"Enter a single character:");
        scanf (" %c", &c);

        if  ( ( c >= 'a'  &&  c <= 'z' )  ||  ( c >= 'A'  &&  c <= 'Z' ) )
            NSLog (@"It's an alphabetic character.");
        else if ( c >= '0'  &&  c <= '9' )
            NSLog (@"It's a digit.");
        else
            NSLog (@"It's a special character.");
    }

    return 0;
}
```

```
// Program to evaluate simple expressions of the form
//     number operator number
//

// Implement a Calculator class

#import <Foundation/Foundation.h>

@interface Calculator: NSObject

// accumulator methods
- (void) setAccumulator: (double) value;
- (void) clear;
- (double) accumulator;

// arithmetic methods
- (void) add: (double) value;
- (void) subtract: (double) value;
- (void) multiply: (double) value;
- (void) divide: (double) value;
@end

@implementation Calculator
{
    double accumulator;
}

- (void) setAccumulator: (double) value
{
    accumulator = value;
}

- (void) clear
{
    accumulator = 0;
}

- (double) accumulator
{
    return accumulator;
}

- (void) add: (double) value
{
    accumulator += value;
}

- (void) subtract: (double) value
{
    accumulator -= value;
}

- (void) multiply: (double) value
{
    accumulator *= value;
}

- (void) divide: (double) value
{
    accumulator /= value;
}
@end

int main (int argc, char * argv[])
{
    @autoreleasepool {
        double      value1, value2;
        char        operator;
        Calculator  *deskCalc = [[Calculator alloc] init];

        NSLog (@"Type in your expression.");
        scanf ("%lf %c %lf", &value1, &operator, &value2);

        [deskCalc setAccumulator: value1];
        if ( operator == '+' )
            [deskCalc add: value2];
        else if ( operator == '-' )
            [deskCalc subtract: value2];
        else if ( operator == '*' )
            [deskCalc multiply: value2];
        else if ( operator == '/' )
            [deskCalc divide: value2];

        NSLog(@"%.2f", [deskCalc accumulator]);
    }

    return 0;
}
```

```
// Program to evaluate simple expressions of the form
// value operator value

#import <Foundation/Foundation.h>

// Insert interface and implementation sections for
// Calculator class here

int main (int argc, char * argv[])
{
    @autoreleasepool {
        double  value1, value2;
        char    operator;

        Calculator *deskCalc = [[Calculator alloc] init];

        NSLog (@"Type in your expression.");
        scanf ("%lf %c %lf", &value1, &operator, &value2);

        [deskCalc setAccumulator: value1];

        if  ( operator == '+' )
            [deskCalc add: value2];
        else if ( operator == '-' )
            [deskCalc subtract: value2];
        else if ( operator == '*' )
            [deskCalc multiply: value2];
        else if ( operator == '/' )
            if  ( value2 == 0 )
                NSLog (@"Division by zero.");
            else
                [deskCalc divide: value2];
        else
            NSLog (@"Unknown operator.");

        NSLog (@"%.2f", [deskCalc accumulator]);
    }

    return 0;
}
```

```
- (void) divide: (double) value
{
    if (value != 0.0)
        accumulator /= value;
    else {
        NSLog (@"Division by zero.");
        accumulator = NAN;
    }
}
```

```
if ( expression == value1 )
{
   program statement
   program statement
   ...
}
else if ( expression == value2 )
{
   program statement
   program statement
   ...
}
...
else if ( expression == valuen )
{
   program statement
   program statement
   ...
}
else
{
   program statement
   program statement
   ...
}
```

```
// Program to evaluate simple expressions of the form
//     value operator value
//

#import <Foundation/Foundation.h>

// Insert interface and implementation sections for
// Calculator class here

int main (int argc, char * argv[])
{
    @autoreleasepool {
        double value1, value2;
        char operator;

        Calculator *deskCalc = [[Calculator alloc] init];

        NSLog (@"Type in your expression.");
        scanf ("%lf %c %lf", &value1, &operator, &value2);

        [deskCalc setAccumulator: value1];

        switch ( operator ) {
            case '+':
                [deskCalc add: value2];
                break;

            case '-':
                [deskCalc subtract: value2];
                break;

            case '*':
                [deskCalc multiply: value2];
                break;

            case '/':
                [deskCalc divide: value2];
                break;

            default:
                NSLog (@"Unknown operator.");
                break;
        }

        NSLog (@"%.2f", [deskCalc accumulator]);
    }

    return 0;
}
```

```
switch ( operator )
{
    ...
    case '*':
    case 'x':
        [deskCalc multiply: value2];
        break;
    ...
}
```

```
// Program to generate a table of prime numbers

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int   p, d, isPrime;

        for ( p = 2; p <= 50; ++p ) {
            isPrime = 1;

            for ( d = 2; d < p; ++d )
                if ( p % d == 0 )
                    isPrime = 0;

            if ( isPrime != 0 )
                NSLog (@"%i ", p);
        }
    }

    return 0;
}
```

```
if ( 100 )
NSLog (@"This will always be printed.");
```

```
while ( char != 'e' && count != 80 )
```

```
// Program to generate a table of prime numbers
// second version using BOOL type and predefined values

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int  p, d;
        BOOL  isPrime;

        for ( p = 2;  p <= 50;  ++p ) {
            isPrime =  YES;

            for ( d = 2;  d < p;  ++d )
                if ( p % d == 0  )
                    isPrime =  NO;

            if ( isPrime == YES )
                NSLog (@"%i ", p);
        }

        return 0;
    }
}
```

```
condition ? expression1 : expression2
```

```
max_value = ( a > b ) ? a : b;
```

```
sign = ( number < 0 ) ? -1 : ( ( number == 0 ) ? 0 : 1);
```

```
NSLog (@"Sign = %i", ( number < 0 ) ? -1
 : ( number == 0 ) ? 0 : 1);
```

```
condition ? condition : expression
```

```
Begin Calculations
10 S       Set Accumulator to 10
= 10.000000 Contents of Accumulator
2 /        Divide by 2
= 5.000000 Contents of Accumulator
55 -       Subtract 55
= -50.000000
100.25 S   Set Accumulator to 100.25
= 100.250000
4 *        Multiply by 4
= 401.000000
0 E        End of program
= 401.000000
End of Calculations.
```

```
#import "Fraction.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction * myFraction = [[Fraction alloc] init];

        // set fraction to 1/3

        [myFraction setNumerator: 1];
        [myFraction setDenominator: 3];

        // display the fraction

        NSLog (@"The value of myFraction is:");
        [myFraction print];
    }

    return 0;
}
```

```
//
// Fraction.h
// FractionTest
//
// Created by Steve Kochan on 10/6/13.
// Copyright (c) 2013 ClassroomM. All rights reserved.
//

#import <Foundation/Foundation.h>

// The Fraction class

@interface Fraction : NSObject

- (void) print;
- (void) setNumerator: (int) n;
- (void) setDenominator: (int) d;
- (int) numerator;
- (int) denominator;
- (double) convertToNum;

@end
```

