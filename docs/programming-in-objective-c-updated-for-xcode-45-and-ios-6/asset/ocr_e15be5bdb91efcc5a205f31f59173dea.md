There are a lot more buttons in Program 21.2 than in the first application. Most of the complexity in the view controller’s implementation file revolves around building the fractions and displaying them. As noted, as a digit button 0–9 gets pressed, the action method clickDigit: gets executed. That method calls the processDigit: method to tack the digit onto the end of the number that’s being built in the variable currentNumber. That method also adds the digit to the current display string that’s kept in the variable displayString, and updates the display:

```
-(void) processDigit: (int) digit
{
    currentNumber = currentNumber * 10 + digit;

    [displayString appendString: [NSString stringWithFormat: @"%i", digit]];
    [display setText: displayString];
}
```

When the = key is pressed, the clickEquals: method gets invoked to perform the operation. The calculator performs the operation between the two fractions, storing the result in its accumulator. This accumulator is fetched inside the clickEquals: method, and the result is added to the display.

# The Fraction Class

The Fraction class remains largely unchanged from earlier examples in this text. There is a new convertToString method that was added to convert a fraction to its equivalent string representation. Program 21.2 shows the Fraction interface file followed immediately by the corresponding implementation file.

# Program 21.2 Fraction.h Interface File

```
#import <UIKit/UIKit.h>

@interface Fraction : NSObject {
    int numerator,
        denominator;
}

@property int numerator, denominator;

-(void) print;
-(void) setTo: (int) n over: (int) d;
-(Fraction *) add: (Fraction *) f;
-(Fraction *) subtract: (Fraction *) f;
-(Fraction *) multiply: (Fraction *) f;
-(Fraction *) divide: (Fraction *) f;
-(void) reduce;
-(BOOL) convertToNum;
-(NSString *) convertToString;

@end
```