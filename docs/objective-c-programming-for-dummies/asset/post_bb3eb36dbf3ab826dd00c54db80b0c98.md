
The methods and instance variables you declared in this class will enable you to do the following:

- 1. `createWithCountry:andBudget:withExchangeRate:`’s arguments will enable you to initialize a new `Destination` with the country you are headed to (as you can see, as you factor the code, I have you add additional functionality that you can use), the amount you want to budget, and the current exchange rate.

- 2. Create the Budget object previously created in `main`. This was the first goal in the section “Get out of/into main.”

- 3. Create and manage a `Transaction` array. This supports the second goal in the section “Get out of/into main,” earlier in this chapter.

- 4. Enable `main` (the controller surrogate) to send transaction amounts to the `Destination` object (by sending the `spendCash:` and `chargeCreditCard:` messages). The `Destination` object can then, in turn, create and manage the appropriate `Transaction` objects and send them the `spend:` message. This was the balance of the second goal in the section “Get out of/into main.”

- 5. Enable `main` (by sending the `leftToSpend` message) to ask the model for the information it needs to deliver to the surrogate user interface. This displays how much money remains in the budget.

Notice the instance variables that reference other objects — the `transactions` array and `theBudget`. This is a model for what makes a composite object and how it gets its work done — using other objects to distribute the work.

Object-oriented programmers like to think of composite objects like `Destination` as having a “has a” relationship to their parts. The destination “has a” budget, for example.

Now, it’s time to take a look at how to implement these methods.

## Implementing the methods

Enter the bold code in Listing 11-3 into the `Destination.m` file.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_286_0.png)

### Listing 11-3: Destination.m

```objective-c
#import "Destination.h"

#import "CashTransaction.h"
#import "CreditCardTransaction.h"
#import "Budget.h"
#import "Transaction.h"

@implementation Destination

- (void) createWithCountry: (NSString*) theCountry
        andBudget: (double) budgetAmount
        withExchangeRate: (double) theExchangeRate{
    transactions = [[NSMutableArray alloc]
        initWithCapacity:10];

    theBudget = [Budget new];
    [theBudget createBudget:budgetAmount
        country: theCountry
        withExchangeRate:theExchangeRate];
    NSLog (@"I'm off to %@", theCountry);
}

- (void) spendCash: (double) amount {
    Transaction *aTransaction = [CashTransaction new];
    [aTransaction createTransaction:amount
        forBudget:theBudget];
    [transactions addObject:aTransaction];
    [aTransaction spend];
}

- (void) chargeCreditCard: (double) amount {
    Transaction *aTransaction = [CreditCardTransaction new];
    [aTransaction createTransaction:amount
        forBudget:theBudget];
    [transactions addObject:aTransaction];
    [aTransaction spend];
}

- (double) leftToSpend {
    return [theBudget returnBalance];
}

@end
```

All of this is pretty straightforward. It is either what was being done in main before or new code to implement the new functionality.

This new function is as follows:

- - A new method leftToSpend: It is there, as I said, to provide the user interface with the data it needs to display. (This also requires adding a new method to Budget, as you see next.)

- - A new NSLog statement:

```objective-c
NSLog (@"I'm off to %@", theCountry);
```

This statement in Destination is not intended to be part of the user interface — you are just including it to trace program execution (I also use it to illustrate some points about memory management in Chapter 13). It uses my newly minted country instance variable.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_288_0.png)

You may notice that Xcode flags the one line of code in the method leftToSpend as an error. Xcode is correct: The statement return [theBudget returnBalance]; is trying to send the message returnBalance to the Budget object, only you haven't modified the Budget.h or Budget.m file yet. Xcode is your loyal servant, pointing out that what it sees is a mistake. You can safely ignore this because I have you enter the modifications to Budget next.

## Modifying the Budget class

Finishing the implementation of the Destination object's functionality as the interface to the model requires that you make changes to the Budget class. Because the Destination object is responsible for reporting to the controller the amount left to spend, it needs to get the amount from the Budget object, requiring you to add a new method, returnBalance, to Budget. And in line with factoring all your code to move all user-interface functionality out of the model objects, you also need to remove the “user interface” from Budget — that is, the NSLog statements. You do all of this by following these steps: . .

- 1. Delete the bold, italic, underlined code in Listing 11-4 in the Budget.m file. Then add the code in bold.

### Listing 11-4: Budget.m

```objective-c
#import "Budget.h"

@implementation Budget

- (void) createBudget: (double) aBudget
withExchangeRate: (float) anExchangeRate {

exchangeRate = anExchangeRate;
budget = aBudget;
}

- (void) spendDollars: (double) dollars {
budget -= dollars;
//NSLog(@"Converting %.2f US dollars into foreign currency leaves $.2f", dollars, budget);
}

- (void) chargeForeignCurrency: (double) foreignCurrency {
exchangeTransaction = foreignCurrency*exchangeRate;
budget -= exchangeTransaction;
//NSLog(@"Charging %.2f in foreign currency leaves $.2f", foreignCurrency, budget);
}

- (double) returnBalance {
return budget;
}

@end
```

- 2. Add the code in bold in Listing 11-5 to the Budget.h file.

### Listing 11-5: Budget.h

```objective-c
#import <Foundation/Foundation.h>

@interface Budget : NSObject {
float exchangeRate;
double budget;
double exchangeTransaction;
}

- (void) createBudget: (double) aBudget
withExchangeRate: (float) anExchangeRate;
- (void) spendDollars: (double) dollars ;
- (void) chargeForeignCurrency: (double) foreignCurrency;
- (double) returnBalance;
@end
```

## Removing UI type functionality from the Transaction objects

Because you are moving all the user-interface functionality out of the model, you can delete the Transaction’s trackSpending message used by CashTransaction and CreditCardTransaction. You implement comparable functionality in main.

Delete the bold, italic, underlined code in Listings 11-6 through 11-9.

### Listing 11-6: Transaction.h

```objective-c
#import <Foundation/Foundation.h>
@class Budget;
@interface Transaction : NSObject {
    Budget *budget;
    NSNumber *amount;
}
- (void) createTransaction: (double) theAmount forBudget: (Budget*) aBudget;
- (void) spend;
//- (void) trackSpending: (double) theAmount;
@end
```

### Listing 11-7: Transaction.m

```objective-c
#import "Transaction.h"
#import "Budget.h"
@implementation Transaction
- (void) createTransaction: (double) theAmount forBudget: (Budget*) aBudget {
    budget = aBudget;
    amount = @( theAmount );
}

- (void) spend {
}

//- (void) trackSpending: (double) theAmount {
//-     NSLog(@"You are about to spend another %.2f",
//-             theAmount);
//- }

@end
```

### Listing 11-8: CashTransaction.m

```objective-c
#import "CashTransaction.h"
#import "Budget.h"

@implementation CashTransaction

- (void) spend {

//[self trackSpending:[amount doubleValue]];
[budget spendDollars:[amount doubleValue]];
}

@end
```

### Listing 11-9: CreditCardTransaction.m

```objective-c
#import "CreditCardTransaction.h"
#import "Budget.h"

@implementation CreditCardTransaction

- (void) spend {

//[super trackSpending:[amount doubleValue]];
[budget chargeForeignCurrency:[amount doubleValue]];
}

@end
```

## Coding the New main

That leaves only main. As I said, the functionality that remains there acts as a surrogate for the user interface and controller.

Because the changes you need to make to main are so significant, it's easier to delete everything in main and start from scratch. So, in the main.m file, replace main with Listing 11-10. (Notice that you no longer need that long list of #imports in main, shown in the following code, because now its sole interface to the model is through Destination.)

```objective-c
#import "Budget.h"
#import "Transaction.h"
#import "CashTransaction.h"
#import "CreditCardTransaction.h"
```

### Listing 11-10: The New main Function in Vacation.m

```objective-c
#import <Foundation/Foundation.h>
#import "Destination.h"

int main (int argc, const char * argv[]) {
 Destination* europe = [Destination new];
 NSString* europeText = [[NSString alloc]
 initWithFormat:@"%@, %@Europe"];
 [europe createWithCountry:europeText andBudget:1000.00
 withExchangeRate:1.25];
 Destination* england = [Destination new];
 NSString* englandText = [[NSString alloc]
 initWithFormat:@"%@, %@England"];
 [england createWithCountry:englandText andBudget:2000.00
 withExchangeRate:1.50];

 for (int n = 1; n < 2; n++) {
 double transaction = n*100.00;
 NSLog(@"Sending a %.2f cash transaction", transaction);
 [europe spendCash:transaction];
 NSLog(@"Remaining budget %.2f", [europe leftToSpend]);
 NSLog(@"Sending a %.2f cash transaction", transaction);
 [england spendCash:transaction];
 NSLog(@"Remaining budget %.2f", [england leftToSpend]);
 }

 int n = 1;
```
