+   7. Delete the commented-out bold, italic, underlined code and add the code in bold to the Destination+ATM.m file.

```
#import "Destination+ATM.h"
#import "Transaction.h"
#import "ATMTransactionDelegate.h"

@implementation Destination (ATM)

- (void) useATM: (double) amount {
    ATMTransactionDelegate *aTransactionDelegate =
    [ATMTransactionDelegate alloc] init];
    Transaction *aTransaction = [[Transaction alloc]
    initWithAmount: amount forBudget: theBudget];
    aTransaction.delegate = aTransactionDelegate;
    [transactions addObject:aTransaction];
    [aTransaction spend];
}

@end
```

The new useATM: method is almost the same as the previous destination methods; you even added the transaction to the transactions array. The only difference here is that you are creating both a Transaction object and a delegate that will implement the spend: message and updating the transaction object with its delegate in the useATM: method.

Figure 16-3 shows the relationship among the Destination+ATM's useATM:, the Transaction's spend:, and the ATMTransaction Delegate's spend: methods.

Figure 16-3:
From use-
ATM: to
Transaction
spend: to
ATM
Transaction
spend:.

![](bbox=[0.17, 0.67, 0.86, 0.93])