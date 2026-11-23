

```
syncAgent.RemoteProvider = prcCustSync;
syncAgent.Customers.SyncDirection =
    SyncDirection.Bidirectional;

// Sync changes with the server.
syncStats = syncAgent.Synchronize();

// The above call to syncAgent.Synchronize
// retrieved all customer table changes
// that had been made at the server
// between the previous call and this
// call and placed them in our
// SQL Server CE Northwind database here
// on the device.
// We need to display that table to
// our user. We will use a data bound
// data table to do so.
daptCust.Fill(dsetNorthwind.Customers);
dgrdCustomers.DataSource =
    dsetNorthwind.Customers;
}
catch (Exception exSync)
{
    MessageBox.Show(exSync.Message);
    throw;
}
return syncStats;
}
```

请注意，该例程首先为我们的服务创建一个代理对象，然后使用该代理对象来创建另一个更通用的代理对象。接着创建 SyncAgent，并将通用代理对象的引用传递给它。一旦设置了任何其他 SyncAgent 属性，代理就知道需要同步什么以及使用什么服务来执行同步。然后代理的 Synchronize 方法执行同步，并将结果以 SyncStats 结构的形式返回。

SyncAgent 对象是数据同步的核心对象。虽然它位于设备上，但你可以将其视为位于服务器端数据存储和客户端 SQL Server CE 数据库之间。应用程序在运行时需要执行的任何操作，以影响或更改同步行为，都将通过调用 SyncAgent 对象或其包含对象之一的方法、设置属性或响应其引发的事件来完成。

例如，在本演示的后面部分，我们需要获取关于同步失败的行的信息。我们将通过处理由 SyncAgent 对象内部的某个对象引发的事件来实现这一点。

关于同步代码的最后一条评论：同步完成后，我们立即将 SQL Server CE 的 Northwind Customers 表中的行加载到类型化数据集的 Customers 表中。通常，这不是个好主意。数据集包含我们尝试上传到服务器的数据。同步后，SQL Server CE 数据库包含从服务器接收的数据。如果某行的同步失败，客户端版本将位于数据集表中；服务器端版本将位于 SQL Server CE 表中。在协调差异时，我们可能需要同时访问这两个版本。

在启动同步的菜单项中，我们进行一些 UI 设置，调用同步例程，并显示结果。清单 8.13 显示了此代码。

```
private void mnuSynchronize_Click(object sender,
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
            "Rows sent. succeeded",
            syncStats.TotalChangesUploaded,
            "Rows sent. UploadChangesApplied",
            "Rows received. total",
            syncStats.TotalChangesDownloaded,
            "Rows received. succeeded",
            syncStats.TotalChangesDownloaded));
    Cursor.Current = Cursors.Default;
}
```

向应用程序添加代码到此结束。现在是时候运行应用程序并查看结果了。

![](img/2f1aa64dd495785f02701c4a6de4cd61_480_0.png)

## 图 8.27：设备已与服务器同步

我们首先运行应用程序，从菜单中选择“同步”，如果需要则选择两次，以确保设备和服务器上的数据相同，如图 8.27 所示。

现在我们使用数据修改例程对客户端数据版本进行更改；参见图 8.28。我们还使用 SQL Server Management Studio 对服务器上的数据进行非冲突更改。我们将几个 $ 插入到前两个 B 客户的 CompanyName 列中，如图 8.29 所示。

现在我们可以同步了。再次选择我们的“同步”菜单项。这次我们收到图 8.30 所示的响应。从图 8.30 可以看出，我们的四行已修改数据被发送到服务器，在服务器上修改，并回显给我们。为什么我们的修改行会被返回给我们？原因与许多读者编写代码以立即检索新插入/更新的行相同。新插入/更新的行通常包含由

![](img/2f1aa64dd495785f02701c4a6de4cd61_480_1.png)

## 图 8.28：待处理的客户端更改

![](img/2f1aa64dd495785f02701c4a6de4cd61_481_0.png)

## 图 8.29：待处理的服务器端更改

![](img/2f1aa64dd495785f02701c4a6de4cd61_481_1.png)

## 图 8.30：查看非冲突结果

并非由客户端提供，而是由数据库引擎提供。系统分配的主键、GUID 列、默认值和触发器生成的值都是这种情况的示例。客户端不必请求新插入/修改的行，服务会自动将该行返回给客户端。

此外，我们可以看到，由其他客户端（在此例中为 Management Studio）添加的行也会被传送到我们的客户端，这与我们预期一致。

现在让我们尝试一些冲突更新。首先，我们将数据重置为演示开始时的状态。再次同步，如果需要则同步两次，以确保两个位置的数据相同。（参见图 8.27。）与之前一样，我们通过运行数据修改例程在设备上修改数据。（参见图 8.28。）但这次，在 Management Studio 中，我们修改了设备上正在并发修改的两行相同的行，如图 8.31 所示。当我们同步设备时，我们收到图 8.32 所示的结果。

![](img/2f1aa64dd495785f02701c4a6de4cd61_482_0.png)

## 图 8.31：修改两行

![](img/2f1aa64dd495785f02701c4a6de4cd61_482_1.png)

## 图 8.32：查看冲突结果

返回到我们设备的四行中，有两行是我们发送到服务器并被服务器接受的行，包括在行插入/更新过程中在服务器上添加的任何值。另外两行是我们发送到服务器但未被服务器接受的行。发送回设备的是行*在服务器上当前的状态*。也就是说，我们现在拥有该行的服务器端版本，可以将其呈现给用户，以查看她是否想要重新提交相同的更新。

## 8.6.2.4 处理并发错误

正如我们刚才看到的，行可能无法同步；任一端所做的更改可能在另一端不可接受。因此，我们为演示添加了最后一项功能。对于每个同步失败的行，我们需要确定是哪一行、在哪里被拒绝（服务器或客户端）以及被拒绝的原因。

行可能同步失败的可能原因由 Microsoft 在 ConflictType 枚举器中指定；参见表 8.4。

## 表 8.4：同步错误

| 冲突类型 | 含义 |
| :--- | :--- |
| ClientDeleteServerUpdate | 客户端删除了服务器已更新的行 |
| ClientInsertServerInsert | 客户端和服务器都插入了具有相同主键值的行 |
| ClientUpdateServerDelete | 服务器删除了客户端已更新的行 |
| ClientUpdateServerUpdate | 客户端和服务器都更新了同一行 |

请注意，ClientDeleteServerDelete 不是错误。任何客户端希望删除行且行已被删除的场景都不是错误。行已被删除，并且其中的值可能与客户端认为的不同，这一事实无关紧要。

我们从 SyncAgent 对象开始；该对象的 Synchronize 方法执行并监控整个同步过程。SyncAgent 对象持有两个 SyncProvider 对象的引用：一个用于与服务器通信，另一个用于与客户端通信。在我们的应用程序中，一个是 SQL Server 2005 提供程序，另一个是 SQL Server CE 提供程序。在同步过程中，每当由于并发冲突导致客户端或服务器端无法插入、更新或删除行时，相应的提供程序就会引发 ApplyChangeFailed 事件。要处理冲突，我们需要在应用程序中处理该事件。为了说明，我们将检测发生在客户端的失败；检测服务器端失败的代码高度相似。

将引发 ApplyChangeFailed 事件的是 SyncAgent 的 LocalProvider 属性对象。为了使此事件对 IntelliSense 可见，我们需要将 LocalProvider 转换为运行时将驻留在该属性中的特定提供程序类；通常是 SqlCeClientSyncProvider 或 DbServerClientSyncProvider。因此，我们的事件注册代码是：

```
((SqlCeClientSyncProvider)
(syncAgent.LocalProvider))
.ApplyChangeFailed +=
new EventHandler
<ApplyChangeFailedEventArgs>
(FormData_ApplyChangeFailed);
```

