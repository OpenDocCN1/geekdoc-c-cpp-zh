```
{
    Console.WriteLine("Main-Transaction was aborted, {0}",
    ex.Message);
}
}
static void TransactionCompleted(object sender,
TransactionEventArgs e)
{
    Utilities.DisplayTransactionInformation("TX completed",
    e.TransactionInformation);
}
static void TaskMethod()
{
    try
    {
        using (var scope = new TransactionScope())
        {
            Transaction.Current.TransactionCompleted +=
            TransactionCompleted;
            Utilities.DisplayTransactionInformation("Task TX",
            Transaction.Current,TransactionInformation);
            scope.Complete();
        }
    }
    catch (TransactionAbortedException ex)
    {
        Console.WriteLine("TaskMethod-Transaction was aborted, {0}",
    ex.Message);
    }
}
```

As shown in the following output, after starting the application, the transactions from the two threads are completely independent. The transaction from the new thread has a different transaction ID. The transaction ID differs by the number that is added to the GUID. You've seen this already with nested scopes:

```
Main task TX
Creation Time: 21:41:25
Status: Active
Local ID: fie736ae-8ab4-4540-b71e-3de272ffc476:1
Distributed ID: 00000000-0000-0000-0000-000000000000

TX completed
Creation Time: 21:41:25
Status: Committed
Local ID: fie736ae-8ab4-4540-b71e-3de272ffc476:1
Distributed ID: 00000000-0000-0000-0000-000000000000

Task TX
Creation Time: 21:41:25
Status: Active
Local ID: fie736ae-8ab4-4540-b71e-3de272ffc476:2
Distributed ID: 00000000-0000-0000-0000-000000000000

TX completed
Creation Time: 21:41:25
Status: Committed
Local ID: fie736ae-8ab4-4540-b71e-3de272ffc476:2
Distributed ID: 00000000-0000-0000-0000-000000000000
```