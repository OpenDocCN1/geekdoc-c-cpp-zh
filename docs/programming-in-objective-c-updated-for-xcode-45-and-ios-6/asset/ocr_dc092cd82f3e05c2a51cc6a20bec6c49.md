```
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
}

    currentNumber = 0;
}

-(IBAction) clickOver: (id) sender
{
    [self storeFracPart];
    isNumerator = NO;
    [display setText: [display stringByAppendingString: @" /"]];
    [display setNeedsDisplay];
}

// Arithmetic Operation keys

-(IBAction) clickPlus: (id) sender
{
    [self processOp: @"+"];
}

-(IBAction) clickMinus: (id) sender
{
    [self processOp: @"-"];
}

-(IBAction) clickMultiply: (id) sender
{
    [self processOp: @"*"];
}

-(IBAction) clickDivide: (id) sender
{
    [self processOp: @"/"];
}

// Misc. Keys

-(IBAction) clickEquals: (id) sender
{
    [self storeFracPart];
    [myCalculator performOperation: op];
}
```