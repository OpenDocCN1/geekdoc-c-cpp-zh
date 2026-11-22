```
- (void) spendDollars: (double) dollars ;
- (void) chargeForeignCurrency: (double) foreignCurrency;
- (double) returnBalance;
@end
```

# Removing UI type functionality from the Transaction objects

Because you are moving all the user-interface functionality out of the model, you can delete the Transaction’s trackSpending message used by CashTransaction and CreditCardTransaction. You implement comparable functionality in main.

Delete the bold, italic, underlined code in Listings 11-6 through 11-9.

# Listing 11-6: Transaction.h

```
#import <Foundation/Foundation.h>
@class Budget;
@interface Transaction : NSObject {
    Budget *budget;
    NSNumber *amount;
}
- (void) createTransaction: (double) theAmount forBudget: (Budget*) aBudget;
- (void) spend:
//- (void) trackSpending: (double) theAmount;
@end
```

# Listing 11-7: Transaction.m

```
#import "Transaction.h"
#import "Budget.h"
@implementation Transaction
- (void) createTransaction: (double) theAmount forBudget: (Budget*) aBudget {
```