

```objective-c
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    @autoreleasepool {
        int sum;
        /* COMPUTE RESULT */
        sum = 25 + 37 - 19;
        // DISPLAY RESULTS
        NSLog (@"The answer is %i", sum);
    }
    return 0;
}
```

```objective-c
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    @autoreleasepool {
        int answer, result;
        answer = 100;
        result = answer - 10;
        NSLog (@"The result is %i\n", result + 5);
    }
    return 0;
}
```

yourCar = [Car new];   // get a new car

[yourCar prep];                 // get it ready for first-time use
[yourCar drive];                // drive your car
[yourCar wash];                 // wash your car
[yourCar getGas];               // put gas in your car if you need it
[yourCar service];              // service your car

[yourCar topDown];              // if it's a convertible
[yourCar topUp];
currentMileage = [yourCar odometer];

[yourCar setSpeed: 55];         // set the speed to 55 mph

```objective-c
// Simple program to work with fractions
#import <Foundation/Foundation.h>
int main (int argc, char * argv[])
{
    @autoreleasepool {
        int numerator = 1;
        int denominator = 3;
        NSLog (@"The fraction is %i/%i", numerator, denominator);
    }
    return 0;
}
```

```objective-c
// Program to work with fractions - class version

#import <Foundation/Foundation.h>

//---- @interface section ----

@interface Fraction: NSObject

- (void) print;
- (void) setNumerator: (int) n;
- (void) setDenominator: (int) d;

@end

//---- @implementation section ----

@implementation Fraction
{
    int  numerator;
    int  denominator;
}
- (void) print
{
    NSLog (@"%i/%i", numerator, denominator);
}

- (void) setNumerator: (int) n
{
    numerator = n;
}

- (void) setDenominator: (int) d
{
    denominator = d;
}

@end

//---- program section ----

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *myFraction;

        // Create an instance of a Fraction

        myFraction = [Fraction alloc];
        myFraction = [myFraction init];

        // Set fraction to 1/3

        [myFraction setNumerator: 1];
        [myFraction setDenominator: 3];

        // Display the fraction using the print method

        NSLog (@"The value of myFraction is:");
        [myFraction print];
    }
    return 0;
}
```

@interface NewClassName: ParentClassName
    propertyAndMethodDeclarations;
@end

```objective-c
//---- @interface section ----

@interface Fraction: NSObject

- (void) print;
- (void) setNumerator: (int) n;
- (void) setDenominator: (int) d;

@end
```

- (double) retrieveDoubleValue;

- (void) setNumerator: (int) n;
- (void) setDenominator: (int) d;

@implementation NewClassName
{
    memberDeclarations;
}
methodDefinitions;
@end

```objective-c
//--- @implementation section ---
@implementation Fraction
{
    int numerator;
    int denominator;
}

- (void) print
{
    NSLog (@"%i/%i", numerator, denominator);
}

- (void) setNumerator: (int) n
{
    numerator = n;
}

- (void) setDenominator: (int) d
{
    denominator = d;
}

@end
```

```objective-c
//--- program section ---

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *myFraction;

        // Create an instance of a Fraction and initialize it

        myFraction = [Fraction alloc];
        myFraction = [myFraction init];

        // Set fraction to 1/3

        [myFraction setNumerator: 1];
        [myFraction setDenominator: 3];

        // Display the fraction using the print method

        NSLog (@"The value of myFraction is:");
        [myFraction print];
    }

    return 0;
}
```

myFraction = [Fraction alloc];

myFraction = [myFraction init];

myFraction = [[Fraction alloc] init];

Fraction *myFraction = [[Fraction alloc] init];

// Set fraction to 1/3
[myFraction setNumerator: 1];
[myFraction setDenominator: 3];

// Display the fraction using the print method
NSLog (@"The value of myFraction is:");
[myFraction print];

```objective-c
// Program to work with fractions - cont'd

#import <Foundation/Foundation.h>

//---- @interface section ----

@interface Fraction: NSObject

- (void) print;
- (void) setNumerator: (int) n;
- (void) setDenominator: (int) d;

@end

//---- @implementation section ----

@implementation Fraction
{
   int numerator;
   int denominator;
}

- (void) print
{
   NSLog (@"%i/%i", numerator, denominator);
}

- (void) setNumerator: (int) n
{
   numerator = n;
}

- (void) setDenominator: (int) d
{
   denominator = d;
}

@end
```

```objective-c
//---- program section ----

int main (int argc, char * argv[])
{
    @autoreleasepool {
    
        Fraction *frac1 = [[Fraction alloc] init];
        Fraction *frac2 = [[Fraction alloc] init];
    
        // Set 1st fraction to 2/3
    
        [frac1 setNumerator: 2];
        [frac1 setDenominator: 3];
    
        // Set 2nd fraction to 3/7
    
        [frac2 setNumerator: 3];
        [frac2 setDenominator: 7];
    
        // Display the fractions
    
        NSLog (@"First fraction is:");
    
        [frac1 print];
    
        NSLog (@"Second fraction is:");
        [frac2 print];
    
    }
    return 0;
}
```

```objective-c
// Program to access instance variables - cont'd

#import <Foundation/Foundation.h>

//---- @interface section ----

@interface Fraction: NSObject

- (void) print;
- (void) setNumerator: (int) n;
- (void) setDenominator: (int) d;
- (int) numerator;
- (int) denominator;

@end

//---- @implementation section ----

@implementation Fraction
{
   int numerator;
   int denominator;
}

- (void) print
{

   NSLog (@"%i/%i", numerator, denominator);
}

- (void) setNumerator: (int) n
{

   numerator = n;
}

- (void) setDenominator: (int) d
{

   denominator = d;
}

- (int) numerator
{
    return numerator;
}

- (int) denominator
{
    return denominator;
}

@end

//---- program section ----

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *myFraction = [[Fraction alloc] init];

        // Set fraction to 1/3

        [myFraction setNumerator: 1];
        [myFraction setDenominator: 3];

        // Display the fraction using our two new methods

        NSLog (@"The value of myFraction is: %i/%i",
               [myFraction numerator], [myFraction denominator]);
    }

    return 0;
}
```

myFraction 的值是 1/3

```objective-c
NSLog (@"The value of myFraction is: %i/%i",
       [myFraction numerator], [myFraction denominator]);
```

Fraction *myFraction = [Fraction new];

Int playNextSong 6_05 _callloc Xx alphaBetaRoutine clearScreen _1312 z ReInitialize _ A$

```objective-c
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int   integerVar = 100;
        float floatingVar = 331.79;
        double doubleVar = 8.44e+11;
        char   charVar = 'W';

        NSLog (@"integerVar = %i", integerVar);
        NSLog (@"floatingVar = %f", floatingVar);
        NSLog (@"doubleVar = %e", doubleVar);
        NSLog (@"doubleVar = %g", doubleVar);
        NSLog (@"charVar = %c", charVar);
    }

    return 0;
}
```

```objective-c
// Illustrate the use of various arithmetic operators

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int a = 100;
        int b = 2;
        int c = 25;
        int d = 4;
        int result;

        result = a - b;      // subtraction
        NSLog (@"a - b = %i", result);

        result = b * c;      // multiplication
        NSLog (@"b * c = %i", result);

        result = a / c;      // division
        NSLog (@"a / c = %i", result);

        result = a + b * c;  // precedence
        NSLog (@"a + b * c = %i", result);

        NSLog (@"a * b + c * d = %i", a * b + c * d);
    }

    return 0;
}
```
