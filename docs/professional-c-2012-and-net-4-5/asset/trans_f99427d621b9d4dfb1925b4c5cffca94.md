

## ADO.NET 事务

让我们从传统的 ADO.NET 事务开始。如果你不手动创建事务，每个 SQL 语句都有一个单独的事务。但是，如果多个语句需要参与同一个事务，则必须手动创建事务才能实现这一点。

以下代码段展示了如何使用 ADO.NET 事务。SqlConnection 类定义了 BeginTransaction 方法，该方法返回 SqlTransaction 类型的对象。然后必须将此事务对象与参与事务的每个命令关联。要将命令与事务关联，请将 SqlCommand 类的 Transaction 属性设置为 SqlTransaction 实例。为了使事务成功，必须调用 SqlTransaction 对象的 Commit 方法。如果发生错误，必须调用 Rollback 方法，所有更改都将被撤销。你可以借助 try/catch 检查错误，并在 catch 块中执行回滚（代码文件 DataAccess/CourseData.cs）：

```
using System;
using System.Data.SqlClient;
using System.Diagnostics;
using System.Threading.Tasks;

namespace Wrox.ProCSharp.Transactions
{
    public class CourseData
    {
        public async Task AddCourseAsync(Course course)
        {
            var connection = new SqlConnection(Properties.Settings.Default.ConnectionManagementConnectionString);
            SqlCommand courseCommand = connection.CreateCommand();
            courseCommand.CommandText =
                @"INSERT INTO Courses (Number, Title) VALUES (@Number, @Title);";
            await connection.OpenAsync();
            SqlTransaction tx = connection.BeginTransaction();
            try
            {
                courseCommand.Transaction = tx;
                courseCommand.Parameters.AddWithValue("@Number", course.Number);
                courseCommand.Parameters.AddWithValue("@Title", course.Title);
                await courseCommand.ExecuteNonQueryAsync();
                tx.Commit();
            }
            catch (Exception ex)
            {
                Trace.WriteLine("Error: " + ex.Message);
                tx.Rollback();
                throw;
            }
            finally
            {
                connection.Close();
            }
        }
    }
}
```

如果多个命令应在同一事务中运行，则每个命令都必须与事务关联。因为事务与连接关联，所以这些命令中的每一个也必须与同一连接实例关联。ADO.NET 事务不支持跨多个连接的事务；它始终是与一个连接关联的本地事务。

当使用多个对象（例如类 `Course` 和 `CourseDate`）创建对象持久化模型，并且这些对象应在一个事务中持久化时，使用 ADO.NET 事务会变得非常困难。在这种情况下，有必要将事务传递给参与同一事务的所有对象。

> **注意** ADO.NET 事务不是分布式事务。在 ADO.NET 事务中，很难让多个对象在同一事务上工作。

## System.EnterpriseServices

企业服务提供大量免费服务。其中之一是自动事务。如今，企业服务主要被 `System.Transactions`、WCF 和 Windows 应用服务器等新技术所取代。企业服务的事务特性影响了 `System.Transactions` 的功能，这就是在此简要介绍企业服务的原因。

使用 System.EnterpriseServices 进行事务处理的优势在于，无需显式处理事务；事务由运行时自动创建。你只需将带有事务要求的特性 `[Transaction]` 添加到类即可。`AutoComplete` 特性标记方法以自动设置事务的状态位：如果方法成功，则设置成功位，因此事务可以提交。如果发生异常，则事务中止：

```
using System;
using System.Data.SqlClient;
using System.EnterpriseServices;
using System.Diagnostics;

namespace Wrox.ProCSharp.Transactions
{
    [Transaction(TransactionOption.Required)]
    public class CourseData : ServicedComponent
    {
        [AutoComplete]
        public void AddCourse(Course course)
        {
            var connection = new SqlConnection(
                Properties.Settings.Default.CourseManagementConnectionString);
            SqlCommand courseCommand = connection.CreateCommand();
            courseCommand.CommandText =
                "INSERT INTO Courses (Number, Title) VALUES (@Number, @Title)";
            connection.Open();
            try
            {
                courseCommand.Parameters.AddWithValue("@Number", course.Number);
                courseCommand.Parameters.AddWithValue("@Title", course.Title);
                courseCommand.ExecuteNonQuery();
            }
            finally
            {
                connection.Close();
            }
        }
    }
}
```

使用 System.EnterpriseServices 创建事务的一大优势是，多个对象可以轻松在同一事务中运行，并且事务会自动登记。缺点是它需要 COM+ 托管模型，并且使用此技术功能的类必须派生自基类 ServicedComponent。

## System.Transactions

命名空间 System.Transactions 随 .NET 2.0 推出，为 .NET 应用程序带来了现代事务编程模型。

此命名空间提供了几个依赖的 TransactionXXX 类。Transaction 是所有事务类的基类，定义了所有事务类可用的属性、方法和事件。CommittableTransaction 是唯一支持提交的事务类。该类具有 Commit 方法；所有其他事务类只能执行回滚。类 DependentTransaction 用于依赖于另一个事务的事务。依赖事务可以依赖于从可提交事务创建的事务。然后，依赖事务会添加到可提交事务的结果中，无论其是否成功。类 SubordinateTransaction 与分布式事务协调器 (DTC) 配合使用。该类表示不是根事务但可以由 DTC 管理的事务。

下表描述了 Transaction 类的属性和方法：

| 事务类成员 | 说明 |
|---|---|
| Current | Current 属性是一个静态属性，不需要实例。如果存在环境事务，Transaction.Current 将返回该事务。环境事务将在本章后面讨论。 |
| IsolationLevel | IsolationLevel 属性返回 IsolationLevel 类型的对象。IsolationLevel 是一个枚举，定义其他事务对事务中间结果的访问权限。这体现了 ACID 中的“I”；并非所有事务都是隔离的。 |
| TransactionInformation | TransactionInformation 属性返回一个 TransactionInformation 对象，该对象提供有关事务当前状态、事务创建时间以及事务标识符的信息。 |
| EnlistVolatile EnlistDurable EnlistPromotableSinglePhase | 使用这些登记方法，可以登记参与事务的自定义资源管理器。 |
| Rollback | 使用 Rollback 方法，可以中止事务并撤销所有内容，将所有结果设置为事务之前的状态。 |
| DependentClone | 使用 DependentClone 方法，可以创建依赖于当前事务的事务。 |
| TransactionCompleted | TransactionCompleted 是在事务完成时（无论成功或不成功）触发的事件。使用类型为 TransactionCompletedEventHandler 的事件处理程序对象，可以访问事务对象并读取其状态。 |

为了演示 System.Transactions 的功能，位于单独程序集中的以下示例类 Utilities 提供了一些静态方法。方法 AbortTx 根据用户输入返回 true 或 false。方法 DisplayTransactionInformation 获取一个 TransactionInformation
