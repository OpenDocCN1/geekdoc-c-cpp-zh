Finally, we define methods to handle storing the operation to be performed (clickPlus, clickMinus, clickMultiply, clickDivide), carrying out the actual calculation when the = key is pressed (clickEquals), clearing the current operation (clickClear), and separating the numerator from the denominator when the Over key is pressed (clickOver). Several methods (processDigit:, processOp:, and storeFracPart) are defined to assist in the aforementioned chores. Program 21.2 shows the implementation file for this controller class.

# Program 21.2 Fraction_CalculatorViewController.m Implementation File

```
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
self.displayString = [[NSMutableString stringWithCapacity: 40];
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
```