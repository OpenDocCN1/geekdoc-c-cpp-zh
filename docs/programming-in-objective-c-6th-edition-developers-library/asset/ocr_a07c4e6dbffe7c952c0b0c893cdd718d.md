```
accumulator.numerator = 0;
accumulator.denominator = 0;
}

-(Fraction *) performOperation: (char) op
{
    Fraction *result;

    switch (op) {
    case '+':
        result = [operand1 add: operand2];
        break;
    case '-':
        result = [operand1 subtract: operand2];
        break;
    case '*':
        result = [operand1 multiply: operand2];
        break;
    case '/':
        result = [operand1 divide: operand2];
        break;
    }

    accumulator.numerator = result.numerator;
    accumulator.denominator = result.denominator;

    return accumulator;
}
@end
```

# Designing the User Interface

You'll design your interface by selecting your Main.storyboard file and laying out the buttons and label as depicted in Figure 21.17. (Of course, feel free to design the interface to your liking.)

Make the connection from each digit button you lay out in your view to the clickDigit: method. Do this by Control-click-dragging each button in turn to the clickDigit: method either in the interface or implementation file for your view controller. Also, for each digit button, in the Inspector pane set the Tag value to the number that corresponds to the button's title. So, for the digit button labeled 0, set the Tag value to 0, for the digit button labeled 1, set the Tag value to 1, and so on.

Draw the remaining buttons in the View window and make the corresponding connections. That's it! Your interface design is done, and your fraction calculator application is ready for action.

# Summary

Figure 21.20 shows the Xcode project window so that you can see all the files related to the fraction calculator project.