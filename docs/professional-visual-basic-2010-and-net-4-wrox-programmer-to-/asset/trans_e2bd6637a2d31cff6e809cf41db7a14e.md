

这段代码将多个销售订单插入到销售表中。代码的大部分用于设置插入记录的查询，并创建用于插入的随机参数。Using 子句将插入操作包装在隐式事务中。所有识别事务的资源管理器都参与此事务。Using 子句保证在事务完成时释放 TransactionScope 对象。如果发生错误，事务会自动回滚，否则会提交。

使用显式事务需要更多代码，但能更好地控制事务。在此模型中，可以使用 Transaction 类或 CommittableTransaction 类来包装事务。CommittableTransaction 是 Transaction 的子类，正如其名称所示，增加了提交事务的功能。

在显式场景中使用 CommittableTransaction 会将其更改如下：

```
Private Sub MultipleInsertExplicit()
    'insert a number of records into the sales table
    'using explicit transactions

    Dim cmdString As String = "INSERT INTO Sales(stor_id, ord_num, "&
        "ord_date, qty, payterms, title_id) "&
        "VALUES (@storID, @ordNum, @ordDate, "&
        "@Qty, @payterms, @TitleID)"

    Dim cnn As New SqlConnection(cmdString, connection)
    Dim cmd As New SqlCommand(cmdString, connection)
    'add the parameters to the command. We'll set the values later
    With cmd.Parameters
        .Add("@storID", SqlDbType.Char, 4)
        .Add("@ordNum", SqlDbType.VarChar, 20)
        .Add("@ordDate", SqlDbType.DateTime)
        .Add("@qty", TINYINT)
        .Add("@payterms", SqlDbType.VarChar, 12)
        .Add("@titleID", SqlDbType.VarChar, 6)
    End With

    'start Implicit transaction
    Using tx As New CommittableTransaction
        Try
            'insert 10 random records
            For i As Integer = 1 To 10
                cmd.Parameters("@storID").Value = PickRandomStore()
                cmd.Parameters("@ordNum").Value = PickRandomOrderNumber()
                cmd.Parameters("@ordDate").Value = [DateTime].Now
                cmd.Parameters("@qty").Value = (New Random).Next(1, 100)
                cmd.Parameters("@payterms").Value = ("NET 30")
                cmd.Parameters("@titleID").Value = PickRandomTitle()

                cmd.ExecuteNonQuery()
            Next

            'commit the transaction
            tx.Commit()
        Catch ex As Exception
            'if an exception occurs, we rollback the attempt
            'transaction this has been done elsewhere
            tx.Rollback()
            Console.WriteLine(ex.Message)
        End Try
    End Using
End
End Using
```

请注意，现在必须显式提交或回滚事务。还可以将事务变量传递给其他方法以对事务进行投票。如果这样做，可以使用 EnlistTransaction 方法（如果事务将跨多台计算机，则使用 EnlistDistributedTransaction 方法）来登记其他事务容器。一旦成为事务的一部分，就可以使用事务方法来提交或回滚事务的每个部分。

在应用程序中使用 TransactionScope 和 Transaction 类可以大大减少创建和处理事务所需的工作量。通常，使用 TransactionScope 进行隐式事务更简单、出错率更低，应作为首选。

## 创建资源管理器

除了使用 System.Transactions 中的类来管理事务外，还可以使用它们来定义自己的资源管理器。这些资源管理器随后可以与数据库、MSDTC、消息队列等参与事务。定义资源管理器有三个基本步骤：

- 1. 创建登记类。此类用于跟踪资源管理器在事务中的参与情况。也就是说，这是负责对事务是否应完成或回滚进行投票的类。此类应实现 IEnlistmentNotification 接口。
- 2. 将新的登记类登记到事务中。类可参与事务的两种主要方式是 EnlistDurable 或 EnlistVolatile。如果资源管理器将数据永久存储（例如在文件或数据库中），则使用 EnlistDurable；如果资源管理器将其信息存储在内存或其他不可恢复的位置，则使用 EnlistVolatile。
- 3. 实现 IEnlistmentNotification 接口的方法以响应事务的状态。IEnlistmentNotification 接口提供四个方法：Prepare、Commit、Rollback 和 InDoubt。Commit 和 Rollback 不言自明，用于事务的这两个阶段。Prepare 在 Commit 之前调用，用于确定是否可以提交事务。最后，如果事务存疑，则会调用 InDoubt。这种情况可能发生在事务协调器丢失对某个资源管理器的跟踪时。

为什么要定义自己的资源管理器，而不是直接使用 SQL Server 等现有资源管理器？您可能希望将数据存储在不直接参与事务的其他数据库中。或者，您可能希望为通常不支持事务的组件添加事务行为。例如，ASP.NET 中的缓存使用事务添加项。您可以扩展此行为，将 ASP.NET 缓存添加方法包装在事务中并回滚条目。这可能是您希望将缓存用作内存数据存储的系统的一部分。虽然不使用事务也可以工作，但添加事务支持可以确保，如果数据库写入因任何原因失败，则可以将条目从缓存中回滚。

## LINQ TO SQL

使用数据库的开发人员一直存在逻辑脱节问题。应用程序的大部分使用一种语言（Visual Basic）编写，而数据访问（或至少是查询）使用 SQL 编写。在 Visual Basic 中，使用对象进行编程意味着可以使用代码的绝妙强类型功能。您可以轻松地在命名空间中导航，在 Visual Studio IDE 中使用调试器，等等。但是，当您访问数据时，会发现情况截然不同。您将进入一个非强类型的世界，调试非常痛苦甚至根本不存在。您最终会花费大部分时间将字符串作为命令发送到数据库。作为开发人员，您还必须了解底层数据及其结构，以及所有数据点之间的关系。

Microsoft 提供了 LINQ 作为一个轻量级门面，为底层数据存储提供强类型接口。LINQ 使开发人员能够停留在惯用的编码环境中，并将底层数据作为可与 IDE、IntelliSense 甚至调试器协同工作的对象来访问。

使用 LINQ，您创建的查询现在与 .NET Framework 中您惯用的其他内容一起成为一等公民。当您开始处理所使用的数据存储的查询时，您会很快意识到它们现在的工作方式和行为就像系统中的类型一样。这意味着您现在可以使用任何 .NET 兼容语言，以前所未有的方式查询底层数据存储。

## LINQ TO SQL AND VISUAL BASIC

特别是 LINQ to SQL，它是一种针对 SQL Server 数据库提供强类型接口的方法。您会发现，LINQ to SQL 提供的方法是当前查询 SQL Server 最简单的方法。它不仅仅是查询数据库中的单个表；例如，如果您调用 Microsoft 示例 pubs 数据库的 authors 表，并希望从同一数据库中提取每个作者的标题，则 LINQ 将使用表之间的关系并代您生成查询。LINQ 将查询数据库并为您加载数据以供使用（同样是强类型）。

请记住，LINQ to SQL 不仅用于查询数据；您还可以执行所需的 INSERT、UPDATE 和 DELETE 语句。

此外，您可以与整个过程交互并自定义执行的操作，以将您自己的业务逻辑添加到任何 CRUD 操作（CREATE/READ/UPDATE/DELETE）中。

Visual Studio 与 LINQ to SQL 高度集成，因为它提供了广泛的用户界面，使您能够设计将要使用的 LINQ to SQL 类。

以下部分演示如何设置 LINQ to SQL 实例并从 pubs 数据库中提取项。

## 使用 LINQ to SQL 检索数据：创建控制台应用程序

为说明如何使用 LINQ to SQL，LinqReading 示例首先调用 pubs 数据库中的单个表，并使用该表将一些结果填充到屏幕上。

下一步是添加 LINQ to SQL 类。使用 LINQ to SQL 时的一大优势是，Visual Studio 出色地简化了此过程。Visual Studio 提供了一种名为对象关系设计器（O/R Designer）的对象关系映射设计器，使您能够以可视化方式设计对象到数据库的映射。

要开始此任务，请右键单击解决方案，并从提供的菜单中选择“添加 | 新建项”。在“添加新项”对话框的项目中，选择“LINQ to SQL 类”选项，如图 10-4 所示。

![](img/855329d412afe94041d9d66af91073f1_465_0.png)

图 10-4

