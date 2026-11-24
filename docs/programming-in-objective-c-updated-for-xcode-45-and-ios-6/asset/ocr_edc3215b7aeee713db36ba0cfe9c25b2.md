```
@implementation Fraction
-(void) print
{
    NSLog (@"%i/%i", numerator, denominator);
}
-(void) setNumerator: (int) n
{
    numerator = n;
}
-(void) setDenominator: (int) d
{
    denominator = d;
}
-(int) numerator
{
    return numerator;
}
-(int) denominator
{
    return denominator;
}
-(double) convertToNum
{
    if (denominator != 0)
        return (double) numerator / denominator;
    else
        return 1.0;
}
@end
```

Note that the interface file is imported into the implementation file with the following statement:

```
#import "Fraction.h"
```

This is done so that the compiler knows about the class and methods you declared for your Fraction class and so that it can also ensure consistency between the two files. Recall also that you don't normally redeclare the class's instance variables inside the implementation section (although you can), so the compiler needs to get that information from the interface section contained in Fraction.h.

Another thing you should note is that the file that is imported is enclosed in a set of double quotes, not < and > characters, as was the case with <Foundation/Foundation.h>. The double quotes are used for local files (files that you create) instead of system files, and