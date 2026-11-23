![](bbox=[0.145, 0.085, 0.715, 0.245])

FIGURE 25-3

# # DEPENDENT TRANSACTIONS

With dependent transactions, you can influence one transaction among multiple tasks or threads. A dependent transaction depends on another transaction and influences the outcome of the transaction.

The sample application DependentTransactions creates a dependent transaction for a new task. TxTask is the method of the new task, in which a DependentTransaction object is passed as a parameter. Information about the dependent transaction is shown with the helper method DisplayTransactionInformation. Before the task exits, the Complete method of the dependent transaction is invoked to define the outcome of the transaction. A dependent transaction can define the outcome of the transaction by calling either the Complete or the Rollback method. The Complete method sets the success bit. If the root transaction finishes, and if all dependent transactions have set the success bit to true, the entire transaction succeeds. If any of the dependent transactions set the abort bit by invoking the Rollback method, then the entire transaction aborts:

```
static void TxTask(object obj)
{
   var tx = obj as DependentTransaction;
   Utilities.DisplayTransactionInformation("Dependent Transaction*",
      tx.TransactionInformation);

   Thread.Sleep(3000);

   tx.Complete();

   Utilities.DisplayTransactionInformation("Dependent TX Complete*",
      tx.TransactionInformation);
}
```

With the DependentTransaction method, first a root transaction is created by instantiating the class CommittableTransaction, and the transaction information is shown. Next, the method tx.DependentClone creates a dependent transaction. This dependent transaction is passed to the method TxTask, which is defined as the entry point of a new task.

The method DependentClone requires an argument of type DependentCloneOption, which is an enumeration with the values BlockCommitUntilComplete and RollbackIfNotComplete. This option is important if the root transaction completes before the dependent transaction. Setting the option to RollbackIfNotComplete, the transaction aborts if the dependent transaction didn't invoke the Commit method before the Commit method of the root transaction. Setting the option to BlockCommitUntilComplete, the method Commit waits until the outcome is defined by all dependent transactions.