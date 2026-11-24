
Finally, we define methods to handle storing the operation to be performed (clickPlus, clickMinus, clickMultiply, clickDivide), carrying out the actual calculation when the = key is pressed (clickEquals), clearing the current operation (clickClear), and separating the numerator from the denominator when the Over key is pressed (clickOver). Several methods (processDigit:, processOp:, and storeFracPart) are defined to assist in the aforementioned chores. Program 21.2 shows the implementation file for this controller class.

## Program 21.2 Fraction_CalculatorViewController.m Implementation File

```objc
#import "Fraction_CalculatorViewController.h"
@implementation Fraction_CalculatorViewController
@synthesize display, displayString;
- (void)dealloc {
[display release];
[displayString release];
[myCalculator release];
[super dealloc];
}
- (void) viewDidLoad {
// Override point for customization after application launch
firstOperand = YES;
isNumerator = YES;
self.displayString = [NSMutableString stringWithCapacity: 40];
myCalculator = [[Calculator alloc] init];
}
- (void) processDigit: (int) digit {
currentNumber = currentNumber * 10 + digit;
[displayString appendString:
[NSString stringWithFormat: @"%i", digit]];
display.text = displayString;
}
- (IBAction) clickDigit: (UIButton *) sender {
int digit = sender.tag;
[self processDigit: digit];
}
- (void) processOp: (char) theOp {
NSString *opStr;
op = theOp;
switch (theOp) {
    case '+':
        opStr = @" + ";
        break;
    case '-':
        opStr = @" - ";
        break;
    case '*':
        opStr = @" x ";
        break;
    case '/':
        opStr = @" ÷ ";
        break;
}
[self storeFracPart];
firstOperand = NO;
isNumerator = YES;
[displayString appendString: opStr];
display.text = displayString;
}
```

```objc
-(void) storeFracPart
{
    if (firstOperand) {
        if (isNumerator) {
            myCalculator.operand1.numerator = currentNumber;
            myCalculator.operand1.denominator = 1; // e.g. 3 * 4/5 =
        }
        else
            myCalculator.operand1.denominator = currentNumber;
    }
    else if (isNumerator) {
        myCalculator.operand2.numerator = currentNumber;
        myCalculator.operand2.denominator = 1; // e.g. 3/2 * 4 =
    }
    else
        myCalculator.operand2.denominator = currentNumber;
    firstOperand = YES;
    currentNumber = 0;
}
```

```objc
-(IBAction) clickOver
{
    [self storeFracPart];
    isNumerator = NO;
    [displayString appendString: @" / "];
    display.text = displayString;
}
```

```objc
// Arithmetic Operation keys
-(IBAction) clickPlus
{
    [self processOp: '+'];
}

-(IBAction) clickMinus
{
    [self processOp: '-'];
}

-(IBAction) clickMultiply
{
    [self processOp: '*'];
}

-(IBAction) clickDivide
{
    [self processOp: '/'];
}

// Misc. Keys

-(IBAction) clickEquals
{
    if ( firstOperand == NO ) {
        [self storeFracPart];
        [myCalculator performOperation: op];

        [displayString appendString: @" = "];
        [displayString appendString: [myCalculator.accumulator
            convertToString]];
        display.text = displayString;

        currentNumber = 0;
        isNumerator = YES;
        firstOperand = YES;
        [displayString setString: @""];
    }
}

-(IBAction) clickClear
{
    isNumerator = YES;
    firstOperand = YES;
    currentNumber = 0;
    [myCalculator clear];

    [displayString setString: @""];
    display.text = displayString;
}

@end
```

The calculator's window still contains just one label as in the previous application, and we still call it `display`. As the user enters a number digit-by-digit, we need to build the number along the way. The variable `currentNumber` holds the number-in-progress, while the BOOL variables `firstOperand` and `isNumerator` keep track of whether this is the first or second operand entered and whether the user is currently keying in the numerator or the denominator of that operand.

When a digit button is pressed on the calculator, we set it up so that some identifying information will be passed to the clickDigit: method to identify which digit button was pressed. This is done by setting the button’s Tag attribute in the Inspector pane to a unique value for each digit button. In this case, we want to set the tag to the corresponding digit number. So the tag for the button labeled 0 will be set to 0, the tag for the button labeled 1 to 1, and so on. The sender argument sent to the clickDigit: method is the actual UIButton object that was pressed in the iPhone’s window. By accessing the tag property of this object, you can retrieve the value of the button’s tag. This is done in the clickDigit: method as shown:

```objc
- (IBAction) clickDigit: (UIButton *) sender
{
    int digit = sender.tag;

    [self processDigit: digit];
}
```

There are a lot more buttons in Program 21.2 than in the first application. Most of the complexity in the view controller’s implementation file revolves around building the fractions and displaying them. As noted, as a digit button 0–9 gets pressed, the action method clickDigit: gets executed. That method calls the processDigit: method to tack the digit onto the end of the number that’s being built in the variable currentNumber. That method also adds the digit to the current display string that’s kept in the variable displayString, and updates the display:

```objc
-(void) processDigit: (int) digit
{
    currentNumber = currentNumber * 10 + digit;

    [displayString appendString:
        [NSString stringWithFormat: @
```

When the = key is pressed, the clickEquals method gets invoked to perform the operation. The calculator performs the operation between the two fractions, storing the result in its accumulator. This accumulator is fetched inside the clickEquals method, and the result is added to the display.

## The Fraction Class

The Fraction class remains largely unchanged from earlier examples in this text. There is a new convertToString method that was added to convert a fraction to its equivalent string representation. Program 21.2 shows the Fraction interface file followed immediately by the corresponding implementation file.

## Program 21.2 Fraction.h Interface File

```objc
#import <UIKit/UIKit.h>

@interface Fraction : NSObject {
    int numerator;
    int denominator;
}

@property int numerator, denominator;

-(void) print;
-(void) setTo: (int) n over: (int) d;
-(Fraction *) add: (Fraction *) f;
-(Fraction *) subtract: (Fraction *) f;
-(Fraction *) multiply: (Fraction *) f;
-(Fraction *) divide: (Fraction *) f;
-(double) convertToNum;
-(NSString *) convertToString;

@end
```

## Program 21.2 Fraction.m Implementation File

```objc
#import "Fraction.h"

@implementation Fraction

@synthesize numerator, denominator;

-(void) setTo: (int) n over: (int) d
{
    numerator = n;
    denominator = d;
}

-(void) print
{
    NSLog (@"%i/%i", numerator, denominator);
}

-(double) convertToNum
{
    if (denominator != 0)
        return (double) numerator / denominator;
    else
        return NAN;
}

-(NSString *) convertToString
{
    if (numerator == denominator) {
        if (numerator == 0)
            return @"0";
        else
            return @"1";
    }
    else if (denominator == 1)
        return [NSString stringWithFormat: @"%i", numerator];
    else
        return [NSString stringWithFormat: @"%i/%i", numerator, denominator];
}
```

```objc
// add a Fraction to the receiver

-(Fraction *) add: (Fraction *) f
{
    // To add two fractions:
    // a/b + c/d = ((a*d) + (b*c)) / (b * d)

    // result will store the result of the addition
    Fraction *result = [[[Fraction alloc] init] autorelease];

    result.numerator = numerator * f.denominator +
    denominator * f.numerator;
    result.denominator = denominator * f.denominator;

    [result reduce];

    return result;
}
```

```objc
-(Fraction *) subtract: (Fraction *) f
{
    // To sub two fractions:
    // a/b - c/d = ((a*d) - (b*c)) / (b * d)

    Fraction *result = [[[Fraction alloc] init] autorelease];

    result.numerator = numerator * f.denominator -
    denominator * f.numerator;
    result.denominator = denominator * f.denominator;

    [result reduce];

    return result;
}
```

```objc
-(Fraction *) multiply: (Fraction *) f
{
    Fraction *result = [[[Fraction alloc] init] autorelease];

    result.numerator = numerator * f.numerator;
    result.denominator = denominator * f.denominator;

    [result reduce];

    return result;
}
```

```objc
-(Fraction *) divide: (Fraction *) f
{
    Fraction *result = [[[Fraction alloc] init] autorelease];
```
