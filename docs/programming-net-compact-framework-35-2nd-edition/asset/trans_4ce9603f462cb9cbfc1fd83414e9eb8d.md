

![](img/bf92d391bea708e23aaa0fb3cdafba5b_477_0.png)

## 图 8.26: 主窗体及其控件

我们首先以设计模式打开窗体，然后向其添加一个全屏停靠的 DataGrid 控件以及一个包含两个条目的菜单，如图 8.26 所示。

然后我们转到窗体的代码文件。我们需要添加以下内容：用于同步的命名空间声明、用于我们的代理类的命名空间声明；以及用于我们的类型化数据集的命名空间声明；一个用于修改某些客户行的例程；一个用于与服务器同步更改的例程；以及用于显示同步结果的代码。

我们在代码开头添加命名空间声明，如下所示：

```csharp
using Microsoft.Synchronization.Data;
using SyncClnt.WSCustSync;
using SyncClnt.NorthwindDataSetTableAdapters;

namespace SyncClnt
{
    public partial class FormData : Form
```

在窗体的 Load 事件中，我们创建一个类型化数据集和一个表适配器以供后续使用，如下所示：

```csharp
private void FormData_Load(object sender,
    EventArgs e)
{
    dsetNorthwind = new NorthwindDataSet();
    daptCust = new CustomersTableAdapter();
}
```

要在设备上修改一些数据（这些修改随后需要与服务器同步），我们遍历 Customers 数据表的行。对于每个 CustomerId 以字母 A 开头的客户，都会在其 CustomerName 字段开头插入“***”。此代码出现在清单 8.11 中。

## 清单 8.11: 数据修改例程

```csharp
private void mitemModifyData_Click(object sender,
    EventArgs e)
{
    Cursor.Current = Cursors.WaitCursor;
    foreach (NorthwindDataSet.CustomersRow rowCustomer
        in dsNorthwind.Customers)
    {
        if (rowCustomer.CustomerID.StartsWith("A"))
        {
            rowCustomer.CompanyName =
                "*** " + rowCustomer.CompanyName;
        }
    }
    daptCust.Update(dsNorthwind.Customers);
    Cursor.Current = Cursors.Default;
}
```

清单 8.12 显示了通过服务将我们的更改与服务器数据存储进行同步的例程。它有详细的注释。任何包含单词 Cust 的类名都是由我们逐步演示的向导之一编写的。任何包含单词 Sync 但不包含单词 Cust 的类名，都定义在项目引用的某个 Microsoft.Synchronization 库中。

## 清单 8.12: 数据同步例程

```csharp
private SyncStatistics SyncCustomers()
{
    SyncStatistics syncStats;
    try
    {
        // Create a proxy object for the sync service.
        // Use it to create a generic proxy object.
        ServerSyncProviderProxy prxCustSync =
            new ServerSyncProviderProxy(
            new CustCacheSyncServiceClient());
        // Create the sync agent
        // for the Customer table.
        // Assign the proxy table to it.
        // Set it for bi-directional sync.
        CustCacheSyncAgent syncAgent =
            new CustCacheSyncAgent();
        syncAgent.RemoteProvider = prxCustSync;
        syncAgent.Customers.SyncDirection =
            SyncDirection.Bidirectional;

        // Sync changes with the server.
        syncStats = syncAgent.Synchronize();

        // The above call to syncAgent.Synchronize
        // retrieved all Customer table changes
        // that had been made at the server
        // between the previous call and this
        // call and placed them in our
        // SQL Server CE Northwind database here
        // on the device.
        // We need to display that table to
        // our user. We will use a data bound
        // data table to do so.
        daptCust.Fill(dsNorthwind.Customers);
        dgridCustomers.DataSource =
            dsNorthwind.Customers;

    }
    catch (Exception exSync)
    {
        MessageBox.Show(exSync.Message);
        throw;
    }
    return syncStats;
}
```

请注意，该例程首先为我们的服务创建一个代理对象，然后使用该代理对象创建另一个更通用的代理对象。然后创建 SyncAgent，并将通用代理对象的引用传递给它。一旦设置了 SyncAgent 的任何其他属性，代理就知道需要同步什么以及使用什么服务来执行同步。然后，代理的 Synchronize 方法执行同步，并将结果以 SyncStats 结构的形式返回。

SyncAgent 对象是数据同步的核心对象。虽然它位于设备上，但你可以将其视为位于服务器端数据存储和客户端 SQL Server CE 数据库之间。你的应用程序在运行时需要执行的任何操作，以影响或更改同步的行为，都将通过调用 SyncAgent 对象或其包含对象之一的方法、设置属性或响应其引发的事件来完成。

例如，在本演示的后面，我们需要获取同步失败的行的相关信息。我们将通过处理由 SyncAgent 对象内部的某个对象引发的事件来实现这一点。

关于我们的同步代码，最后一点评论：同步完成后，我们立即将 SQL Server CE 的 Northwind Customers 表的行加载到类型化数据集的 Customers 表中。通常，这不是一个好主意。数据集包含我们尝试上传到服务器的数据。同步后，SQL Server CE 数据库包含从服务器接收的数据。如果某行的同步失败，客户端版本将位于数据集表中；服务器端版本将位于 SQL Server CE 表中。在协调差异时，我们可能希望同时访问这两个版本。

在启动同步的菜单选择中，我们进行一些 UI 设置，调用我们的同步例程，并显示结果。清单 8.13 显示了此代码。

## 清单 8.13: 同步菜单处理程序

```csharp
private void mitemSynchronize_Click(object sender,
    EventArgs e)
{
    Cursor.Current = Cursors.WaitCursor;
    SyncStatistics syncStats = SyncCustomers();
    MessageBox.Show(
        string.Format(
            "{1} {2}.{0}" +
            "{3} {4}.{0}" +
            "{5} {6}.{0}" +
            "{7} {8}.{0}" +
            Environment.NewLine,
            "Rows sent: total",
            syncStats.TotalChangesUploaded,
            "Rows sent: succeeded",
            syncStats.UploadChangesApplied,
            "Rows received: total",
            syncStats.TotalChangesDownloaded,
            "Rows received: succeeded",
            syncStats.DownloadChangesApplied));
    Cursor.Current = Cursors.Default;
}
```

为我们的应用程序添加代码到此为止。现在是时候运行应用程序并查看结果了。

![](img/bf92d391bea708e23aaa0fb3cdafba5b_481_0.png)

## 图 8.27: 设备已与服务器同步

我们首先运行应用程序，并从菜单中选择“同步”，如果需要，选择两次，以确保设备和服务器上的数据相同，如图 8.27 所示。

现在我们使用数据修改例程对客户端数据版本进行更改；请参见图 8.28。并且我们使用 SQL Server Management Studio 对服务器上的数据进行非冲突更改。我们将几个 $ 插入到前两个 B 客户的 CompanyName 列中，如图 8.29 所示。

现在我们可以同步了。再次选择我们的“同步”菜单项。这次我们收到如图 8.30 所示的响应。

从图 8.30 中，我们可以看到我们的四行已修改的数据被发送到服务器，在服务器上被修改，并回显给我们。为什么我们的已修改行会被返回给我们？原因与你们许多人编写代码以立即检索新插入/更新的行的原因相同。新插入/更新的行通常包含由数据库引擎而非客户端提供的值。

![](img/bf92d391bea708e23aaa0fb3cdafba5b_481_1.png)

## 图 8.28: 待处理的客户端更改

![](img/bf92d391bea708e23aaa0fb3cdafba5b_482_0.png)

## 图 8.29: 待处理的服务器端更改

![](img/bf92d391bea708e23aaa0fb3cdafba5b_482_1.png)

## 图 8.30: 查看非冲突结果

系统分配的主键、GUID 列、默认值和触发器生成的值都是这种情况的示例。客户端不必请求新插入/修改的行，服务会自动将该行返回给客户端。

此外，我们可以看到，由其他客户端（在此例中为 Management Studio）添加的行也会传送到我们的客户端，正如我们所期望的那样。

现在让我们尝试一些冲突更新。首先，我们将数据恢复到演示开始时的状态。再次同步，如果需要，同步两次，以确保两个位置的数据相同。（请参阅图 8.27。）与之前一样，我们通过运行数据修改例程在设备上修改数据。（请参阅图 8.28。）但这次，在 Management Studio 中，我们修改了设备上正在并发修改的两行相同的行，如图 8.31 所示。当我们同步设备时，我们收到如图 8.32 所示的结果。

