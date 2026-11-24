I think that reads a little better, but the choice is up to you. (Some might actually prefer the first name because it explicitly references the instance variable names contained in the class.) Again, choosing good method names is important for program readability. Writing out the actual message expression can help you pick a good one.

Let's put this new method to work. First, add the declaration of `setTo:over:` to the interface file, as shown in Program 7.2.

# Program 7.2 Interface File: Fraction.h

Click here to view code image

```
#import <Foundation/Foundation.h>

// Define the Fraction class
@interface Fraction : NSObject

@property int numerator, denominator;

- (void) print;
- (void) setTo: (int) n over: (int) d;
- (double) convertToNum;

@end
```

Next, add the definition for the new method to the implementation file.

# Program 7.2 Implementation File: Fraction.m

Click here to view code image

```
#import "Fraction.h"

@implementation Fraction

@synthesize numerator, denominator;

- (void) print
{
    NSLog (@"%i/%i", numerator, denominator);
}

- (double) convertToNum
{
    if (denominator != 0)
        return (double) numerator / denominator;
    else
        return NAN;
}

- (void) setTo: (int) n over: (int) d
{
    numerator = n;
    denominator = d;
}

@end
```