```
@implementation FCViewController
{
    char        op;
    int         currentNumber;
    BOOL        firstOperand, isNumerator;
    Calculator  *myCalculator;
    NSMutableString *displayString;
}

@synthesize display;

- (void) viewDidLoad {
    // Override point for customization after application launch
    firstOperand = YES;
    isNumerator = YES;
    displayString = [NSMutableString alloc stringWithCapacity: 40];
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
}
```