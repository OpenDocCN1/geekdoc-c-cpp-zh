I have (as you might expect) some definite opinions and really mixed feelings about properties, which I explain in the next section. For now, though, you finish the changes to Budget.h.

+   2. Delete the bold, italic, underlined code in Listing 14-4 and add the code in bold to Budget.h.

# Listing 14-4: Budget.h

```
#import <Foundation/Foundation.h>
@class Destination;
@interface Budget : NSObject {
    float    exchangeRate;
    double   budget;
    double   exchangeTransaction;
}
@property (nonatomic) Destination *destination;
//(id) initWithAmount: (double) aBudget withExchangeRate:
//    (double) anExchangeRate;
- (id) initWithAmount: (double) aBudget
    forDestination: (Destination*) aDestination;
- (void) spendDollars: (double) dollars ;
- (void) chargeForeignCurrency: (double) euros;
- (double) returnBalance;
@end
```

You find no surprises here. You added the @class statement to make the compiler happy; added the new property, destination; and made the changes to the init method declaration that you did in the implementation.

Now, look at Listing 14-5, which shows the changes to main.m that allow you to the exchange rate as needed.

+   3. Add the code in bold in Listing 14-5 to main (in the file main.m).

# Listing 14-5: Modifying main in main.m

```
#import <Foundation/Foundation.h>
#import "Destination.h"
int main (int argc, const char * argv[]) {
@autoreleasepool {
NSString* europeText = [[NSString alloc]
```