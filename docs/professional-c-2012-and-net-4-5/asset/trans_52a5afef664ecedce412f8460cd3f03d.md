

| TRANSACTIONSCOPEOPTION 成员 | 描述 |
| :--- | :--- |
| Required | Required 定义该范围需要事务。如果外部范围已包含环境事务，则内部范围使用现有事务。如果不存在环境事务，则创建新事务。如果两个范围共享同一事务，则每个范围都会影响事务的结果。只有当所有范围都设置成功位时，事务才能提交。如果在根范围被释放之前，某个范围未调用 Complete 方法，则事务将中止。 |
| RequiresNew | RequiresNew 始终创建新事务。如果外部范围已定义事务，则内部范围的事务完全独立。两个事务都可以独立提交或中止。 |
| Suppress | 使用 Suppress 时，无论外部范围是否包含事务，该范围都不包含环境事务。 |

The next example defines two scopes. The inner scope is configured to require a new transaction with the option TransactionScopeOption.RequiresNew:

```csharp
using (var scope = new TransactionScope())
{
    Transaction.Current.TransactionCompleted +=
        OnTransactionCompleted;

    Utilities.DisplayTransactionInformation("Ambient TX created",
        Transaction.Current.TransactionInformation);

    using (var scope2 =
        new TransactionScope(TransactionScopeOption.RequiresNew))
    {
        Transaction.Current.TransactionCompleted +=
            OnTransactionCompleted;

        Utilities.DisplayTransactionInformation(
            "Inner Transaction Scope",
            Transaction.Current.TransactionInformation);

        scope2.Complete();
    }

    scope.Complete();
}
```

Running the application, you can see from the following that both scopes have different transaction identifiers, although the same thread is used. With one thread but different ambient transaction identifiers, the transaction identifier just differs in the last number following the GUID.

> NOTE A GUID is a globally unique identifier consisting of a 128-bit unique value.

环境事务已创建
创建时间：11:01:09 PM
线程名称：
本地 ID：7acd176-5c2d-4159-84ab-36b0217e9c84:1
分布式 ID：00000000-0000-0000-0000-000000000000

内部事务范围
创建时间：11:01:09 PM
状态：活动
本地 ID：54ac1276-5c2d-4159-84ab-36b0217c9c84:2
分布式 ID：00000000-0000-0000-0000-000000000000

事务已完成
创建时间：11:01:09 PM
状态：已提交
本地 ID：54ac1276-5c2d-4159-84ab-36b0217c9c84:2
分布式 ID：00000000-0000-0000-0000-000000000000

事务已完成
创建时间：11:01:09 PM
状态：已提交
本地 ID：54ac1276-5c2d-4159-84ab-36b0217c9c84:1
分布式 ID：00000000-0000-0000-0000-000000000000

If you change the inner scope to the setting TransactionScopeOption.Required, you will find that both scopes use the same transaction, and both scopes influence the outcome of the transaction.

## 使用环境事务的多线程

If multiple threads should use the same ambient transaction, you need to do some extra work. An ambient transaction is bound to a thread, so if a new thread is created, it does not have the ambient transaction from the starter thread.

This behavior is demonstrated in the next example. In the Main method, a TransactionScope is created. Within this transaction scope, a new task is started. The main method of the new thread, TaskMethod, creates a new transaction scope. With the creation of the scope, no parameters are passed; therefore, the default option TransactionScopeOption.Required comes into play. If an ambient transaction exists, the existing transaction is used. Otherwise, a new transaction is created (code file MultiThreadingAmbientTx/Program.cs):

```csharp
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
               Transaction.Current.TransactionInformation);
               scope.Complete();
            }
         }
         catch (TransactionAbortedException ex)
         {
            Console.WriteLine("TaskMethod-Transaction was aborted, {0}",
         ex.Message);
         }
      }
   }
}
```

As shown in the following output, after starting the application, the transactions from the two threads are completely independent. The transaction from the new thread has a different transaction ID. The transaction ID differs by the number that is added to the GUID. You've seen this already with nested scopes:

主任务事务
创建时间：21:41:25
状态：活动
本地 ID：f1e736ae-8ab4-4540-b71e-3de272ffc476:1
分布式 ID：00000000-0000-0000-0000-000000000000

事务已完成
创建时间：21:41:25
状态：已提交
本地 ID：f1e736ae-8ab4-4540-b71e-3de272ffc476:1
分布式 ID：00000000-0000-0000-0000-000000000000

任务事务
创建时间：21:41:25
状态：活动
本地 ID：f1e736ae-8ab4-4540-b71e-3de272ffc476:2
分布式 ID：00000000-0000-0000-0000-000000000000

事务已完成
创建时间：21:41:25
状态：已提交
本地 ID：f1e736ae-8ab4-4540-b71e-3de272ffc476:2
分布式 ID：00000000-0000-0000-0000-000000000000

To use the same ambient transaction in another thread, you need the help of dependent transactions. In the next example, a dependent transaction is passed to the new task. The dependent transaction is created from the ambient transaction by calling the DependentClone method on the ambient transaction. With this method, the setting DependentCloneOption.BlockCommitUntilComplete is used so that the calling thread waits until the new task is completed before committing the transaction:

```csharp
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

                Utilities.DisplayTransactionInformation("Main thread TX",
                    Transaction.Current.TransactionInformation);

                Task.Factory.StartNew(TaskMethod,
                    Transaction.Current.DependentClone(
                        DependentCloneOption.BlockCommitUntilComplete));

                scope.Complete();
            }
        }
        catch (TransactionAbortedException ex)
        {
            Console.WriteLine("Main-Transaction was aborted. {0}",
                ex.Message);
        }
    }
}
```

In the method of the thread, the dependent transaction that is passed is assigned to the ambient transaction by using the set accessor of the Transaction.Current property. Now the transaction scope is using the same transaction by using the dependent transaction. When you are finished using the dependent transaction, you need to invoke the Complete method of the DependentTransaction object:

```csharp
static void TaskMethod(object dfx)
{
    var dfx = dependentFx as DependentTransaction;

    try
    {
        Transaction.Current = dfx;

        using (var scope = new TransactionScope())
        {
            Transaction.Current.TransactionCompleted +=
                TransactionCompleted;

            Utilities.DisplayTransactionInformation("Task TX",
                Transaction.Current.TransactionInformation);

            scope.Complete();
        }
    }
    catch (TransactionAbortedException ex)
    {
        Console.WriteLine("TaskMethod-Transaction was aborted. {0}",
            ex.Message);
    }
}
```

