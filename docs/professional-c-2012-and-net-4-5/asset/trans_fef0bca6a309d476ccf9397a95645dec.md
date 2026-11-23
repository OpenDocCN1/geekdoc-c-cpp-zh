

![](img/9fdff676649c44eb6299d9627f96c2c3_778_0.png)

图 25-3

## 依赖事务

使用依赖事务，你可以在多个任务或线程中影响某个事务。依赖事务依赖于另一个事务，并影响该事务的结果。

示例应用程序 DependentTransactions 为新任务创建一个依赖事务。TxTask 是新任务的方法，其中将 DependentTransaction 对象作为参数传递。通过辅助方法 DisplayTransactionInformation 显示有关依赖事务的信息。在任务退出之前，会调用依赖事务的 Complete 方法来定义事务的结果。依赖事务可以通过调用 Complete 或 Rollback 方法来定义事务的结果。Complete 方法设置成功位。如果根事务完成，并且所有依赖事务都已将成功位设置为 true，则整个事务成功。如果任何依赖事务通过调用 Rollback 方法设置了中止位，则整个事务中止：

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

使用 DependentTransaction 方法时，首先通过实例化 CommittableTransaction 类创建一个根事务，并显示事务信息。接下来，方法 tx.DependentClone 创建一个依赖事务。此依赖事务被传递到方法 TxTask，该方法定义为新任务的入口点。

方法 DependentClone 需要一个 DependentCloneOption 类型的参数，这是一个包含 BlockCommitUntilComplete 和 RollbackIfNotComplete 值的枚举。如果根事务在依赖事务之前完成，此选项非常重要。将选项设置为 RollbackIfNotComplete，如果依赖事务在根事务的 Commit 方法之前未调用 Commit 方法，则事务中止。将选项设置为 BlockCommitUntilComplete，Commit 方法将等待，直到所有依赖事务定义结果。

接下来，如果用户未中止事务，则调用 CommittableTransaction 类的 Commit 方法：

> 注意 第 21 章“线程、任务和同步”介绍了线程。

```
static void DependentTransaction()
{
    var tx = new CommittableTransaction();
    Utilities.DisplayTransactionInformation("Root TX created",
        tx.TransactionInformation);

    try
    {
        Task.Factory.StartNew(TxTask, tx.DependentClone(
            DependentCloneOption.BlockCommitUntilComplete));

        if (Utilities.AbortTx())
        {
            throw new ApplicationException("transaction abort");
        }

        tx.Commit();
    }
    catch (Exception ex)
    {
        Console.WriteLine(ex.Message);
        tx.Rollback();
    }

    Utilities.DisplayTransactionInformation("TX finished",
        tx.TransactionInformation);
}
```

应用程序的以下输出显示了根事务及其标识符。由于选项 DependentCloneOption.BlockCommitUntilComplete，根事务在 Commit 方法中等待，直到依赖事务的结果被定义。一旦依赖事务完成，事务即被提交：

```
Root TX created
Creation Time: 8:35:25 PM
Status: Active
Local ID: 501f2e67-cdd8-4e0f-a21f-81a81e4a14a8:1
Distributed ID: 00000000-0000-0000-0000-000000000000

Abort the transaction? (y/n) n

Dependent Transaction
Creation Time: 8:35:25 PM
Status: Active
Local ID: 501f2e67-cdd8-4e0f-a21f-81a81e4a14a8:1
Distributed ID: 00000000-0000-0000-0000-000000000000

Dependent TX Complete
Root TX finished
Creation Time: 8:35:25 PM
Status: Committed
Local ID: 501f2e67-cdd8-4e0f-a21f-81a81e4a14a8:1
Distributed ID: 00000000-0000-0000-0000-000000000000

Creation Time: 8:13:25 PM
Status: Committed
Local ID: 50126e07-cd28-4e0f-421f-a85a8e14a4a8:1
Distributed ID: 00000000-0000-0000-0000-000000000000
```

## 环境事务

System.Transactions 命名空间中类的最大优势是环境事务功能。使用环境事务，无需手动将连接登记到事务中；这由支持环境事务的资源自动完成。

环境事务与当前线程相关联。你可以使用静态属性 Transaction.Current 获取和设置环境事务。支持环境事务的 API 会检查此属性以获取环境事务并登记到该事务中。ADO.NET 连接支持环境事务。

你可以创建一个 CommittableTransaction 对象并将其分配给属性 Transaction.Current 来初始化环境事务。创建环境事务的另一种方法是使用 TransactionScope 类。TransactionScope 类的构造函数创建一个环境事务。

TransactionScope 类的重要方法是 Complete 和 Dispose。Complete 方法为作用域设置成功位，Dispose 方法完成作用域，如果该作用域是根作用域，则提交或回滚事务。

由于 TransactionScope 类实现了 IDisposable 接口，你可以使用 using 语句定义作用域。默认构造函数创建一个新事务。在创建 TransactionScope 实例后立即，通过属性 Transaction.Current 的 get 访问器访问事务，以在控制台上显示事务信息。

为了在事务完成时获取信息，将方法 onTransactionCompleted 设置为环境事务的 TransactionCompleted 事件。

然后创建一个新的 Student 对象，并通过调用 StudentData.AddStudent 方法将其写入数据库。使用环境事务时，无需将 Transaction 对象传递给此方法，因为 SqlConnection 类支持环境事务并自动将其与连接关联。然后，TransactionScope 类的 Complete 方法设置成功位。在 using 语句结束时，TransactionScope 被释放，并执行提交。如果未调用 Complete 方法，Dispose 方法将中止事务：

> 注意 如果 ADO.NET 连接不应登记到环境事务，可以在连接字符串中设置 Enlist=false。

```
static void TransactionScope()
{
    using (var scope = new TransactionScope())
    {
        Transaction.Current.TransactionCompleted +=
            OnTransactionCompleted;

        Utilities.DisplayTransactionInformation("Ambient TX created",
            Transaction.Current.TransactionInformation);
        var s1 = new Student
        {
            FirstName = "Angela",
            LastName = "Nagel",
            Company = "Katrine HIO"
        };
        var db = new StudentData();
        db.AddStudent(s1);
        if (Utilities.AbortTx())
        {
            scope.Complete();
        }
        else
        {
            Console.WriteLine("transaction will be aborted");
        } // scope.Dispose()
    }
}
static void OnTransactionCompleted(object sender,
    TransactionEventArgs e)
{
    Utilities.DisplayTransactionInformation("TX completed",
        e.TransactionInformation);
}
```

运行应用程序，在创建 TransactionScope 类的实例后，可以看到一个活动的环境事务。应用程序的最后输出是来自 TransactionCompleted 事件处理程序的输出，用于显示已完成的事务状态：

```
Ambient TX created
Creation Time: 9:55:40 PM
Status: Active
Local ID: a4dff6b-7266-435e-b90e-f024fd1696e:1
Distributed ID: 00000000-0000-0000-0000-000000000000

Abort the Transaction (y/n) ? n
TX completed
Creation Time: 9:55:40 PM
Status: Committed
Local ID: a4dff6b-7266-435e-b90e-f024fd1696e:1
Distributed ID: 00000000-0000-0000-0000-000000000000
```

## 将嵌入作用域与环境事务结合使用

使用 TransactionScope 类，你还可以嵌套作用域。嵌套作用域可以直接位于外部作用域内，也可以位于从作用域调用的方法中。嵌套作用域可以使用与外部作用域相同的事务，抑制事务，或创建与外部作用域独立的新事务。作用域的要求通过传递给 TransactionScope 类构造函数的 TransactionScopeOption 枚举来定义。

下表描述了 TransactionScopeOption 枚举可用的值及相应功能。

