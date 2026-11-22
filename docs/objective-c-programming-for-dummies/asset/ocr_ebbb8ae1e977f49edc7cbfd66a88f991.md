Here are the steps you took to add the switch statement and loops:

+   1. So that the compiler knows what a Transaction is, you added
+   
+   #import "Transaction.h"

+   2. You deleted the following line of code because you don't need it anymore. (You no longer need to set the number of euros. You do that when you create the Transaction.)
+   
+   double numberEuros = 100;

+   3. You deleted the old NSNumber transactions and the old europe Transactions array:
+   
+   NSNumber *europeDollarTransaction = @100.00;
+   NSNumber *europeDollarTransaction2 = @200.00;
+   
+   NSMutableArray *europeTransactions = [ [NSMutableArray alloc] initWithCapacity:1];
+   [europeTransactions addObject: europeDollarTransaction];
+   [europeTransactions addObject: europeDollarTransaction2];

+   4. You declared the transactions array (notice that you changed the initial specification of the number of entries from 1 to 10) and created and added the transactions in three different kinds of loops. You cleverly used the counter (n) to vary the transaction amount (n*100).
+   
+   NSMutableArray *transactions = [[NSMutableArray alloc] initWithCapacity:10];
+   Transaction *aTransaction;
+   for (int n = 1; n < 11; n++) {
+       aTransaction = [Transaction new];
+       [aTransaction createTransaction: n*100 ofType:cash];
+       [transactions addObject:aTransaction];
+   }
+   
+   int n = 1;
+   while (n < 3) {
+       aTransaction = [Transaction new];
+       [aTransaction createTransaction: n*100 ofType:charge];
+       [transactions addObject:aTransaction];
+       n++;
+   }
+   
+   do {
+       aTransaction = [Transaction new];
+       [aTransaction createTransaction: