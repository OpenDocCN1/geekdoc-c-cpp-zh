```
if (self = [super init]) {
    //budget = aBudget;
    //amount = @(theAmount);
    self.budget = aBudget;
    self.amount = @(theAmount);
    return self;
}
```

```
@end
```

You modified the assignment statements for the budget and amount values because you changed them to properties, so now your code must use them as properties. Changing budget and amount to properties enables other classes — such as ATMTransactionDelegate — to access them directly.

To make sure that the subclasses of Transaction respect the implementation of budget and amount as properties, you need to modify both CashTransaction.m and CreditCardTransaction.m as follows:

+   1. Remove the bold, italic, underlined code and add the code in bold to the CashTransaction.m file.

```
- (void) spend {
    //[budget spendDollars: amount];
    [self.budget spendDollars: self.amount];
}
```

+   2. Remove the bold, italic, underlined code and add the code in bold to the CreditCardTransaction.m file.

```
- (void) spend {
    //[budget chargeForeignCurrency: [amount
    doubleValue]];
    [self.budget chargeForeignCurrency: [self.amount
    doubleValue]];
}
```

The changes to CashTransaction.m and CreditCardTransaction.m simply make sure that your code formally obeys the implementation of budget and amount as properties within the superclass.

Thus far, Destination has never created a Transaction object, and its spend: method has never been invoked. Using delegation, however, requires creating Transaction objects that invoke the delegate’s spend: method in the Transaction object’s spend: method.