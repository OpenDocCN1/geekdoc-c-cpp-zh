

通过应用程序的输出，您可以看到带有其标识符的根事务。由于选项 DependentCloneOption.BlockCommitUntilComplete，根事务在 Commit() 方法中等待，直到依赖事务的结果确定。一旦依赖事务完成，事务即被提交：

```
Root TX created
Creation Time: 8:35:25 PM
Status: Active
Local ID: 50126e07-cd28-4e0f-a21f-a81a8e141a8:1
Distributed ID: 00000000-0000-0000-0000-000000000000

Abort the Transaction (y/n)? n
Dependent Transaction
Creation Time: 8:35:25 PM
Status: Active
Local ID: 50126e07-cd28-4e0f-a21f-a81a8e141a8:1
Distributed ID: 00000000-0000-0000-0000-000000000000

Dependent TX Complete
Root TX finished
Creation Time: 8:35:25 PM
Status: Committed
Local ID: 50126e07-cd28-4e0f-a21f-a81a8e141a8:1
Distributed ID: 00000000-0000-0000-0000-000000000000

Creation Time: 8:35:25 PM
Status: Committed
Local ID: 50126e07-cd28-4e0f-a21f-a81a8e141a8:1
Distributed ID: 00000000-0000-0000-0000-000000000000
```

## 环境事务

System.Transactions 真正的巨大优势在于环境事务功能。使用环境事务，无需手动将连接登记到事务中；这由支持环境事务的资源自动完成。

环境事务与当前线程关联。您可以从静态属性 Transaction.Current 获取和设置环境事务。支持环境事务的 API 会检查此属性以获取环境事务并登记到事务中。ADO.NET 连接支持环境事务。

您可以创建 CommittableTransaction 对象并将其分配给属性 Transaction.Current 以初始化环境事务。创建环境事务的另一种方法是使用 TransactionScope 类。TransactionScope 的构造函数会创建一个环境事务。

TransactionScope 的重要方法是 Complete() 和 Dispose() 方法。Complete() 方法为作用域设置成功位，Dispose() 方法完成作用域，如果作用域是根作用域，则提交或回滚事务。

由于 TransactionScope 类实现了 IDisposable 接口，您可以使用 using 语句定义作用域。默认构造函数创建一个新事务。在创建 TransactionScope 实例后立即，通过属性 Transaction.Current 的 get 访问器访问事务，以在控制台上显示事务信息。

为了在事务完成时获取信息，将方法 OnTransactionCompleted() 设置为环境事务的 TransactionCompleted 事件。

然后创建一个新的 Student 对象，并通过调用 StudentData.AddStudent() 方法将其写入数据库。使用环境事务时，不再需要将 Transaction 对象传递给此方法，因为 SqlConnection 类支持环境事务并会自动将其与连接关联。

> 如果 ADO.NET 连接不应登记到环境事务，可以在连接字符串中设置 Enlist=false。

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
            FirstName = "Ingo",
            LastName = "Rammer",
            Company = "thinktecture"
        };
        var db = new StudentData();
        db.AddStudent(s1);

        if ((Utilities.AbortTX()))
            scope.Complete();
        else
            Console.WriteLine("Transaction will be aborted");
    } // scope.Dispose()
}
```

```
static void OnTransactionCompleted(object sender, TransactionEventArgs e)
{
    Utilities.DisplayTransactionInformation("TX completed",
        e.Transaction.TransactionInformation);
}
```

代码片段 TransactionSamples/Program.cs

运行应用程序后，在创建 TransactionScope 类的实例后，您可以看到一个活动的环境事务。应用程序的最后输出是来自 TransactionCompleted 事件处理程序的输出，用于显示已完成的事务状态：

```
Ambient TX created
Creation Time: 9:55:40 PM
Status: Active
Local ID: a0d6ffb-7266-4365-b9e0-f024f1d696e:1
Distributed ID: 00000000-0000-0000-0000-000000000000

Abort the Transaction (y/n)? n

TX completed
Creation Time: 9:55:40 PM
Status: Committed
Local ID: a0d6ffb-7266-4365-b9e0-f024f1d696e:1
Distributed ID: 00000000-0000-0000-0000-000000000000
```

## 带环境事务的嵌套作用域

使用 `TransactionScope` 类还可以嵌套作用域。嵌套作用域可以直接位于作用域内，也可以位于从作用域调用的方法中。嵌套作用域可以使用与外部作用域相同的事务，抑制事务，或创建与外部作用域独立的新事务。作用域的要求通过传递给 `TransactionScope` 类构造函数的 `TransactionScopeOption` 枚举来定义。

`TransactionScopeOption` 枚举的可用值及其功能在以下表中描述：

| TRANSACTIONSCOPEOPTION 成员 | 描述 |
|---|---|
| Required | Required 定义作用域需要事务。如果外部作用域已包含环境事务，则内部作用域使用现有事务。如果不存在环境事务，则创建新事务。如果两个作用域共享同一事务，则每个作用域都会影响事务的结果。只有当所有作用域都设置成功位时，事务才能提交。如果在根作用域被处置之前，某个作用域未调用 `Complete()` 方法，则事务将中止。 |
| RequiresNew | RequiresNew 始终创建新事务。如果外部作用域已定义事务，则内部作用域的事务完全独立。两个事务可以独立提交或中止。 |
| Suppress | 使用 Suppress 时，无论外部作用域是否包含事务，作用域都不包含环境事务。 |

下一个示例定义了两个作用域，其中内部作用域配置为使用选项 `TransactionScopeOption.RequiresNew` 要求新事务：

```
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
            "Inner Transaction",
            Transaction.Current.TransactionInformation);

        scope2.Complete();
    }
    scope.Complete();
}
```

运行应用程序后，您可以看到两个作用域具有不同的事务标识符，尽管使用的是同一线程。由于不同作用域导致一个线程具有不同的环境事务，事务标识符在 GUID 后的最后一个数字中有所不同。

GUID 是一个由 128 位唯一值组成的全局唯一标识符。

```
Ambient TX created
Creation Time: 11:01:09 PM
Status: Active
Local ID: 54ac1276-5c2d-4159-84ab-36b0217c9c84:1
Distributed ID: 00000000-0000-0000-0000-000000000000
```

```
Inner Transaction Scope
Creation Time: 11:01:09 PM
Status: Active
Local ID: 54ac1276-5c2d-4159-84ab-36b0217c9c84:2
Distributed ID: 00000000-0000-0000-0000-000000000000
```

```
Tx completed
Creation Time: 11:01:09 PM
Status: Committed
Local ID: 54ac1276-5c2d-4159-84ab-36b0217c9c84:2
Distributed ID: 00000000-0000-0000-0000-000000000000
```

```
Tx completed
Creation Time: 11:01:09 PM
Status: Committed
Local ID: 54ac1276-5c2d-4159-84ab-36b0217c9c84:1
Distributed ID: 00000000-0000-0000-0000-000000000000
```

如果将内部作用域更改为设置 TransactionScopeOption.Required，您会发现两个作用域都在使用同一事务，并且两个作用域都会影响事务的结果。

## 带环境事务的多线程

如果多个线程应使用同一环境事务，则需要进行一些额外工作。环境事务绑定到线程，因此如果创建新线程，它没有启动线程的环境事务。

下一个示例演示了此行为。在 Main() 方法中，创建一个 TransactionScope。在此事务作用域内，启动一个新线程。新线程的主方法 Threadmethod() 创建一个新事务作用域。在创建作用域时，未传递参数，因此默认选项 TransactionScopeOption.Required 生效。如果存在环境事务，则使用现有事务。如果不存在环境事务，则创建新事务：

```
using System;
using System.Threading;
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

                    Utilities.DisplayTransactionInformation("Main thread TX",

