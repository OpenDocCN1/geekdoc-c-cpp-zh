Distributed ID: 00000000-0000-0000-0000-000000000000

Inner Transaction Scope
Creation Time: 11:01:09 PM
Status: Active
Local ID: 54ac1276-5c2d-4159-84ab-36b0217c9c84:2
Distributed ID: 00000000-0000-0000-0000-000000000000

TX completed
Creation Time: 11:01:09 PM
Status: Committed
Local ID: 54ac1276-5c2d-4159-84ab-36b0217c9c84:2
Distributed ID: 00000000-0000-0000-0000-000000000000

TX completed
Creation Time: 11:01:09 PM
Status: Committed
Local ID: 54ac1276-5c2d-4159-84ab-36b0217c9c84:1
Distributed ID: 00000000-0000-0000-0000-000000000000

If you change the inner scope to the setting TransactionScopeOption.Required, you will find that both scopes use the same transaction, and both scopes influence the outcome of the transaction.

# Multithreading with Ambient Transactions

If multiple threads should use the same ambient transaction, you need to do some extra work. An ambient transaction is bound to a thread, so if a new thread is created, it does not have the ambient transaction from the starter thread.

This behavior is demonstrated in the next example. In the Main method, a TransactionScope is created. Within this transaction scope, a new task is started. The main method of the new thread, TaskMethod, creates a new transaction scope. With the creation of the scope, no parameters are passed; therefore, the default option TransactionScopeOption.Required comes into play. If an ambient transaction exists, the existing transaction is used. Otherwise, a new transaction is created (code file MultiThreadingAmbientTx/Program.cs):

```
using System;
using System.Threading.Tasks;
using System.Transactions;

namespace Wrox.ProCSharp.Transactions
{
   class Program
   {
      static void Main()
      {
         try
         {
            using (var scope = new TransactionScope())
            {
               Transaction.Current.TransactionCompleted +=
                  TransactionCompleted;

               Utilities.DisplayTransactionInformation("Main task TX",
                  Transaction.Current.TransactionInformation);

               Task.Factory.StartNew(TaskMethod);

               scope.Complete();
            }
         }
         catch (TransactionAbortedException ex)
```