
## Listing 10-2 (continued)

```
// return amount;
//)

//-- (transactionType) returnType {
//
// return type;
//
//@end
```

Here are the steps you took to create the `Transaction` superclass:

- 1. Added #import "Budget.h" so that the `Transaction` class can access the methods of `Budget`.
- 2. Changed the method `createTransaction:ofType:` to `createTransaction:forBudget:`, allowing your code to pass in a `Budget` rather than `aType`.
  
  As I mention earlier, each transaction sends the right message to the `Budget` object, and it has to know what `Budget` it needs to spend against.
- 3. Created an empty `spend` method to be implemented in the subclasses.
- 4. Deleted `returnAmount` and `returnType` because you won't need them anymore — that information was needed by the `switch` statement.
- 5. Added a new method, `trackSpending:`, that shows you how to send messages to inherited methods. (Do that in the `spend:` methods of `CashTransaction` and `CreditCardTransaction`.)
  
  - (void) trackSpending: (double) theAmount;
- 6. Made the necessary changes (in Listing 10-1) to the interface to support the implementation changes.

You also included an `@class` statement. Earlier, I explained that the compiler needed to know certain things about classes that you were using, such as what methods you defined and so on, and the `#import` statement in the implementation (.m) file solved that problem. But when you get into objects that point at other objects, you also need to provide that information in the interface file, which can cause a problem if you have circular dependencies (sounds cool, but it is beyond the scope of this book — to solve that problem, Objective-C introduces the `@class` keyword as a way to tell the compiler that the instance variable `budget`, whose type `Budget` is unknown at the time you’re writing about (yet), is a pointer to that class. Knowing that is enough for the compiler, at least in the interface files. You still have to do the `#import` in the implementation file when you refer to methods of that class, however.

## Adding the files for the new subclasses

Next, you take advantage of what you just did and create two subclasses of Transaction, CashTransaction, and CreditCardTransaction. They inherit all the methods and instance variables of the Transaction class, but each implements its own spend: method. I also have both methods send a message to their superclass's trackSpending: method to show you how to send messages to your superclass.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_266_0.png)

Object-oriented programmers like to think of subclasses like CashTransaction as having an “is a” relationship to their superclasses. A cash transaction “is a” transaction — a CashTransaction “is a” Transaction.

Now, look at how to create the two new subclasses.

First, you need to create four new files, as you do in Chapter 6. Follow these steps:

- 1. Select the `Classes` folder in the Project navigator list.
  
  This tells Xcode to place the new file in the `Classes` folder.
- 2. Choose File>New File (or press ⌘+N) to get the New File dialog.
- 3. In the leftmost column of the dialog, first select Cocoa under OS X; then select the Objective-C class template in the upper-right pane. Click Next.
  
  You see a new dialog asking for some more information.
- 4. Enter `CashTransaction` in the Class field and enter `Transaction` in the Subclass Of drop-down menu; then click Next.
  
  Choose a location to save the new class files (the default location works just fine) and click Create.
- 5. Choose File>New File again (or press ⌘+N) to get the New File dialog.
- 6. In the leftmost column of the dialog, first select Cocoa under OS X; then select the Objective-C class template in the upper-right pane. Click Next.
  
  You see a new dialog asking for some more information.
- 7. This time enter CreditCardTransaction in the Class field and enter Transaction in the Subclass Of drop-down menu; then click Next. Choose a location to save the new class files, and click Create.

You should now have four new files under the classes folder: CashTransaction.h and .m and CreditCardTransaction.h and .m.

## Implementing the new subclasses

Now that you have the files for the new subclasses in place, it’s time to get to work filling those files with code. You do that by adding and deleting the code in Listings 10-3 and 10-4 to the CashTransaction.m and CreditCardTransaction.m files. The CashTransaction.h and CreditCardTransaction.h files don’t require any modification.

## Listing 10-3: CashTransaction.m

```
#import "CashTransaction.h"
#import "Budget.h"

@implementation CashTransaction
- (void) spend {
    [self trackSpending:[amount doubleValue]];
    [budget spendDollars:amount];
}
@end
```

## Listing 10-4: CreditCardTransaction.m

```
#import "CreditCardTransaction.h"
#import "Budget.h"

@implementation CreditCardTransaction
- (void) spend {
    [super trackSpending:[amount doubleValue]];
    [budget chargeForeignCurrency:[amount doubleValue]];
}
@end
```

To add the two new subclasses, you only had to declare the unique behavior in each class. Here are the steps you took to implement these two classes:

- 1. You left the CashTransaction.h and CreditCardTransaction.h files alone, because Xcode did everything necessary to make them subclasses of Transaction. By entering Transaction in the Subclass Of drop-down menu field, you told Xcode that these two classes would have Transaction as their superclass. Xcode created the correct #import statement and @interface statement to ensure this.

Your new subclasses inherit all the methods and instance variables of the Transaction class, which includes all the instance variables and methods it inherits from its superclass and so on up the inheritance hierarchy. (In this case, as you can see, the Transaction superclass is NSObject, so it ends there.) So you're cool when it comes to being able to behave like a good Objective-C object.

Although you didn't do it there, you can also add instance variables to a subclass as well, and as many methods as you need.

- 2. You added the #import for the Budget interface file to the new classes' implementation files because the Budget class is used by the methods in CashTransaction and CreditCardTransaction.

As I explain in Chapter 6, you need to import both interface files so that the compiler can understand what Transaction and Budget are.

- 3. You had CashTransaction and CreditCardTransaction send a message to their superclass's method, trackSpending:.

trackSpending: displays that you are about to spend some money (a feature my wife, for one, thinks is a good idea to remind me that even though the money looks funny, ordering another bottle of wine does cost something). Notice that I had you do this in two different ways:

```
[self trackSpending:[amount doubleValue]];
[super trackSpending:[amount doubleValue]];
```

The first statement shows you how to send messages to methods that are part of your class, which includes those that you inherit. As you can see, even though trackSpending: is defined only in the superclass Transaction, you have inherited trackSpending: and the message to self works fine, although unless you have overridden it, you should really use [super trackSpending: amount]. In this case, self and super are interchangeable, but as you see in the Chapter 12 section “Initializing Objects,” that isn’t always the case.

## Modifying main to use the new classes

Now that you have done all the spadework, you can take the final step in making your program much more extensible and enhanceable. You use that new inheritance-based Transaction class design in main.

To do that, add the code in bold and delete the bold, italic, underlined code in Listing 10-5 to main in the main.m file.

## Listing 10-5: main in main.m

```
#import <Foundation/Foundation.h>
#import "Budget.h"
#import "Transaction.h"
#import "CashTransaction.h"
#import "CreditCardTransaction.h"
int main (int argc, const char * argv[]) {
//double numberPounds = 100;
//NSNumber *euroDollarTransaction = @100.00;
Budget *europeBudget = [Budget new];
[europeBudget createBudget:1000.00
withExchangeRate:1.2500];
Budget *englandBudget = [Budget new];
[englandBudget createBudget:1000.00
withExchangeRate:1.5000];
NSMutableArray *transactions
= [[NSMutableArray alloc] initWithCapacity:10];
Transaction *aTransaction;
for (int n = 1; n < 2; n++) {
//Transaction *aTransaction = [Transaction new];
// [aTransaction createTransaction:n*100 ofType:cash];
[aTransaction createTransaction:n*100
forBudget:europeBudget];
[transactions addObject:aTransaction];
aTransaction = [CashTransaction new];
[aTransaction createTransaction:n*100
forBudget:englandBudget];
[transactions addObject:aTransaction];
}
int n=1;
//while (n < 3) {
```
