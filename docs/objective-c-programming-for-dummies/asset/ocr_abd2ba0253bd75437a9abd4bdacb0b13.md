# Listing 11-4: Budget.m

```
#import "Budget.h"

@implementation Budget

- (void) createBudget: (double) aBudget
withExchangeRate: (float) anExchangeRate {

exchangeRate = anExchangeRate;
budget = aBudget;
}

- (void) spendDollars: (double) dollars {
budget -= dollars;
//NSLog(@"Converting %.2f US dollars into foreign currency
leaves $.2f". dollars, budget);
}

- (void) chargeForeignCurrency: (double) foreignCurrency {
exchangeTransaction = foreignCurrency*exchangeRate;
budget -= exchangeTransaction;
//NSLog(@"Charging %.2f in foreign currency leaves $.2f".
ForeignCurrency. budget);
}

- (double) returnBalance {
return budget;
}

@end
```

2. Add the code in bold in Listing 11-5 to the Budget.h file.

# Listing 11-5: Budget.h

```
#import <Foundation/Foundation.h>

@interface Budget : NSObject {
float exchangeRate;
double budget;
double exchangeTransaction;
}

- (void) createBudget: (double) aBudget
withExchangeRate: (float) anExchangeRate;
```