The local static variable would be set to 0 only once when the program started and would retain its value through successive invocations of the showPage method.

Note the difference between making pageCount a local static variable and making it an instance variable. In the former case, pageCount could count the number of pages printed by all objects invoked the showPage method. In the latter case, the variable would count the number of pages printed by each individual object because each object would have its own copy of pageCount.

Remember that static or local variables can be accessed only from within the method in which they’re defined. So even the static pageCount variable can be accessed only from within showPage. You can move the declaration of the variable outside any method declaration (typically near the beginning of your implementation file) to make it accessible to any methods, like so:

```
#import "Printer.h"
static int pageCount;

@implementation Printer
...
@end
```

Now any instance or class method contained in the file can access the pageCount variable. Chapter 10, “More on Variables and Data Types,” covers this topic of variable scope in greater detail.

Returning to fractions, you can incorporate the code for the reduce method into your Fraction.m implementation file. Don’t forget to declare the reduce method in your Fraction.h interface file as well. With that done, you can test your new method in Program 7.4. Here, we show all three files: the interface file, the implementation file, and the test program file.

# Program 7.4 Interface File: Fraction.h

Click here to view code image

```
#import <Foundation/Foundation.h>
// Define the Fraction class

@interface Fraction : NSObject

@property int numerator, denominator;

-(void) print;
-(void) setTo: (int) n over: (int) d;
-(double) convertToNum;
-(void) add: (Fraction *) f;
-(void) reduce;
@end
```

# Program 7.4 Implementation File: Fraction.m

Click here to view code image

```
#import "Fraction.h"
```