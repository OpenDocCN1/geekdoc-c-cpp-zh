+   - The class's instance variables. Instance variables correspond to the members (variable declarations) in a struct.

+   - The class's methods. Methods correspond to the function prototypes discussed in Chapter 5.

For example, here is the interface for the Budget class:

```
@interface Budget : NSObject {
    float exchangeRate;
    double budget;
    Double exchangeTransaction;
}
- (void) createBudget: (double) aBudget
    withExchangeRate: (float) anExchangeRate;
- (void) spendDollars: (double) dollars ;
- (void) chargeForeignCurrency: (double) foreignCurrency;
@end
```

By convention, class names begin with an uppercase letter (such as Budget); the class's instance variables and methods typically begin with a lowercase letter (such as exchangeRate: and spendDollars:).

Four parts to the interface exist, and I hope you enter them in the empty main file over the next four sections. The parts appear in this order:

+   1. The @interface compiler directive and first line
+   2. The instance variables
+   3. The methods
+   4. The @end compiler directive

# Enter the @interface compiler directive and first line

Enter the following code right after the first line, #import <Foundation/Foundation.h>, and before main:

```
@interface Budget : NSObject {
```

@interface tells the compiler that you are declaring a new class. You also see Xcode automatically adding @end to balance the @interface for you.

Budget : NSObject declares the new class name and links it to its superclass.