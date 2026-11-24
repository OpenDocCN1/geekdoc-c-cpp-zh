Recall that the `stringWithFormat:` method used inside `convertToString:` returns a string given a format string (akin to `NSLog`) and a comma-separated list of arguments. You pass arguments to a method that takes a variable number of arguments by separating them with commas, just as you did when passing the arguments to the `NSLog` function.

# A Calculator Class That Deals with Fractions

Next, it's time to take a look at the `Calculator` class. The concept is similar to the class of the same name we developed earlier in this book. However, in this case, our calculator must know how to deal with fractions. Here are our new `Calculator` class interface and implementation files.

# Program 21.2 Calculator.h Interface File

Click here to view code image

```
#import <UIKit/UIKit.h>
#import "Fraction.h"

@interface Calculator : NSObject

@property (strong, nonatomic) Fraction *operand1;
@property (strong, nonatomic) Fraction *operand2;
@property (strong, nonatomic) Fraction *accumulator;

-(Fraction *) performOperation: (char) op;
-(void) clear;

@end
```

# Program 21.2 Calculator.m Implementation File

Click here to view code image

```
#import "Calculator.h"

@implementation Calculator

@synthesize operand1, operand2, accumulator;

-(id) init
{
    self = [super init];

    if (self) {
        operand1 = [[Fraction alloc] init];
        operand2 = [[Fraction alloc] init];
        accumulator = [[Fraction alloc] init];
    }

    return self;
}

-(void) clear
{
```