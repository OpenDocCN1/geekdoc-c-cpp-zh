
If you have been following along with me, I extend what you do in Chapter 11. If you prefer to start from a clean copy of the project from where you left off, you can use the project at the website found in the Chapter 12 Start Here folder, which is in the Chapter 12 folder.

Because the changes you need to make are quite specific, I just indicate what needs to be deleted with bold, italic, and underline and what needs to be added in bold in each file in Listings 12-3 through 12-8. (Be sure to note the new name instance variable in Transaction.h.)

## Listing 12-3: Budget.h

```
//-- (void) createBudget: (double) aBudget
    withExchangeRate: (float) anExchangeRate;
- (id) initWithAmount: (double) aBudget
    withExchangeRate: (double) anExchangeRate ;
```

## Listing 12-4: Budget.m

```
//-- (void) createBudget: (double) aBudget
    withExchangeRate: (float) anExchangeRate(
//-- exchangeRate = anExchangeRate;
// budget = aBudget;
//--
- (id) initWithAmount: (double) aBudget
    withExchangeRate: (double) anExchangeRate {
    if (self = [super init]) {
        exchangeRate = anExchangeRate;
        budget = aBudget;
    }
    return self;
}
```

## Listing 12-5: Transaction.h

```
@interface Transaction : NSObject
{
    NSString *name;
    Budget *budget;
    NSNumber *amount;
}
//-- void) createTransaction: (double) theAmount
    forBudget: (Budget *) aBudget;
- (id) initWithAmount: (double) theAmount
    forBudget: (Budget *) aBudget;
```

## Listing 12-6: Transaction.m

```
//- (void) createTransaction: (double) theAmount
//    forBudget: (Budget*) aBudget {
//    // budget = aBudget;
//    // amount = theAmount;
// }

- (id) initWithAmount: (double) theAmount
    forBudget: (Budget*) aBudget {
    if (self = [super init]) {
        budget = aBudget;
        amount = @(theAmount);
    }
    return self;
}
```

## Listing 12-7: CashTransaction.m

```
- (id) initWithAmount: (double) theAmount
    forBudget: (Budget*) aBudget {
    if (self = [super initWithAmount:theAmount
        forBudget:aBudget]) {
        name = @"Cash";
    }
    return self;
}
```

## Listing 12-8: CreditCardTransaction.m

```
- (id) initWithAmount: (double) theAmount
    forBudget: (Budget*) aBudget {
    if (self = [super initWithAmount:theAmount
        forBudget:aBudget]) {
        name = @"Credit card";
    }
    return self;
}
```

You probably notice that I didn't have you add a method declaration in the @interface file for the initializer method for either CashTransaction or CreditCardTransaction. That's because the initializer method — initWithAmount:forBudget: — is identical to that declared in the superclass, Transaction. Objective-C knows about the method declared in the superclass, and so when you implement an identical method in the subclass — possibly to do some additional initialization — Objective-C does the right thing.

Because the changes to the Destination class and main are a bit more involved, I include all the code in Listings 12-9 through 12-11.

## Listing 12-9: Destination.h

```
#import <Foundation/Foundation.h>
@class Budget;
@interface Destination : NSObject {
    NSString        *country;
    NSMutableArray  *transactions;
    Budget          *theBudget;
}
//- (void) createWithCountry: (NSString*) theCountry
//    andBudget: (double) budgetAmount
//    withExchangeRate: (double) theExchangeRate;
- (id) initWithCountry: (NSString*) theCountry
//    andBudget: (double) budgetAmount
//    withExchangeRate: (double) theExchangeRate;
- (void) spendWithTransaction: (double) aTransaction;
- (void) chargeCreditCard: (double) aTransaction;
- (double) leftToSpend;
@end
```

## Listing 12-10: Destination.m

```
#import "Destination.h"
#import "CashTransaction.h"
#import "CreditCardTransaction.h"
#import "Budget.h"
#import "Transaction.h"
@implementation Destination
//- (void) createWithCountry: (NSString*) theCountry
//    andBudget: (double) budgetAmount
//    withExchangeRate: (double) theExchangeRate{
// transactions = [[NSMutableArray alloc]
//    initWithCapacity: 10];
// theBudget = [Budget new];
// [theBudget createBudget:budgetAmount withExchangeRate
//    theExchangeRate];
// exchangeRate = theExchangeRate;
// country = theCountry;
// NSLog (@"I'm off to %@", theCountry);
//}

- (id) initWithCountry: (NSString*) theCountry andBudget:
    (double) budgetAmount withExchangeRate:
    (double) theExchangeRate {
    if (self = [super init]) {
    transactions = [[NSMutableArray alloc]
    initWithCapacity:10];
    theBudget = [[Budget alloc]
    initWithAmount:budgetAmount withExchangeRate:
    theExchangeRate];
    country = theCountry;
    NSLog(@"I'm off to %@", theCountry);
    }
    return self;
    }

- (void) spendCash:(double)amount{
    //Transaction *aTransaction = [CashTransaction new];
    //[aTransaction createTransaction:amount forBudget:theBudget];
    Transaction *aTransaction = [[CashTransaction alloc]
    initWithAmount:amount forBudget:theBudget];
    [transactions addObject:aTransaction];
    [aTransaction spend];
    }

- (void) chargeCreditCard: (double) amount{
    //Transaction *aTransaction = [CreditCardTransaction new];
    //[aTransaction createTransaction:amount
    forBudget:theBudget];
    Transaction *aTransaction = [[CreditCardTransaction alloc]
    initWithAmount:amount forBudget:theBudget];
    [transactions addObject:aTransaction];
    [aTransaction spend];
    }

- (double ) returnBalance {
    return [theBudget returnBalance];
    }

@end
```

## Listing 12-11: main in main.m

```
#import <Foundation/Foundation.h>
#import "Destination.h"
int main (int argc, const char * argv[]) {
    //Destination* europe = [Destination new] ;
    NSString* europeText = [NSString alloc]
        initWithFormat:@"%@, %@", @"Europe",
        withExchangeRate:1.25];
    //[europe createWithCountry:europeText andBudget:1000.00
    //    withExchangeRate:1.25];
    Destination* europe = [Destination alloc]
        initWithCountry:europeText andBudget:1000.00
        withExchangeRate:1.25];
    //Destination* england = [Destination new] ;
    NSString* englandText = [NSString alloc]
        initWithFormat:@"%@, %@", @"England",
        withExchangeRate:1.50];
    //[england createWithCountry:englandText andBudget:2000.00
    //    withExchangeRate:1.50];
    Destination* england = [Destination alloc]
        initWithCountry:englandText andBudget:2000.00
        withExchangeRate:1.50];
    for (int n = 1; n < 2; n++) {
        double transaction = n*100.00;
        NSLog (@"Sending a %.2f cash transaction",
            transaction);
        [europe spendCash:transaction];
        NSLog(@"Remaining budget %.2f", [europe leftToSpend]);
        NSLog (@"Sending a %.2f cash transaction",
            transaction);
        [england spendCash:transaction];
        NSLog(@"Remaining budget %.2f", [england
            leftToSpend]);
    }
    int n = 1;
    while (n < 4) {
        double transaction = n*100.00;
        NSLog(@"Sending a %.2f credit card transaction",
            transaction);
        [europe chargeCreditCard:transaction];
        NSLog(@"Remaining budget %.2f", [europe leftToSpend]);
        NSLog(@"Sending a %.2f credit card transaction",
            transaction);
        [england chargeCreditCard:transaction];
        NSLog(@"Remaining budget %.2f", [england
            leftToSpend]);
        n++;
    }
    return 0;
}
```

To make sure that this worked, click the Run button on the Project Window toolbar to build and run the application.

You should see the following in the Debugger Console. This output should be identical to the output in the previous example:

```
I'm off to Europe
I'm off to England
Sending a 100.00 cash transaction
Remaining budget: 900.00
Sending a 100.00 cash transaction
Remaining budget: 1900.00
Sending a 100.00 credit card transaction
Remaining budget: 775.00
Sending a 100.00 credit card transaction
Remaining budget: 1750.00
Sending a 200.00 credit card transaction
Remaining budget: 525.00
Sending a 200.00 credit card transaction
Remaining budget: 1450.00
Sending a 300.00 credit card transaction
Remaining budget: 150.00
Sending a 300.00 credit card transaction
Remaining budget: 1000.00
```

## The Designated Initializer

You can have more than one initializer per class. After you have more than one initializer in a class, according to Cocoa convention, you are expected to designate one as the designated initializer. This designated initializer is usually the one that does the most initialization, and it is the one responsible for invoking the superclass’s initializer. Because this initializer is the one that does the most work, again by convention, the other initializers are expected to invoke it with appropriate default values as needed.

While at some point you will need to explore this topic further, it is really a framework and therefore beyond the scope of this book.
