


```
Select a.ToList()
For Each author In authors
    Console.WriteLine(author.Value)
Next
Console.WriteLine("Press ENTER to exit")
Console.ReadLine()
End Sub
End Module

Code snippet from SimpleDataService

虽然这种 URL 格式使查询数据库相对容易，但在编辑数据时帮助不大。您使用相同的 URL 语法，但通过使用其他一些 HTTP 动词来操作数据库（请参见下表）。

| 动词 | 描述 |
| :--- | :--- |
| POST | 用于创建新条目。您需要在请求正文中包含新条目，使用与查询条目时收到的相同格式。 |
| PUT | 用于更新条目。更新后的条目包含在请求正文中。 |
| DELETE | 用于删除记录 |

## WCF 数据服务客户端库

使用 URL 查询 WCF 数据服务的灵活性很有吸引力，但您几乎不想构建一个每次想要查询或编辑数据库时都要创建 URL 的应用程序。幸运的是，WCF 数据服务还提供了使用 LINQ 操作数据的功能。DS 会将 LINQ 请求转换为相应的 URL。

要使用客户端库，您需要向数据服务添加服务引用（请参见图 12-40）。

![](img/855329d412afe94041d9d66af91073f1_544_0.png)

图 12-40

与其他 WCF 服务一样，添加服务引用会创建服务的客户端代理。然后您可以直接查询对象，DS 会根据您的 LINQ 查询创建相应的 URL。您首先实例化服务的上下文，然后执行查询：

```
Dim context As New PubEntities(URL)
Dim authors = From a In context.authors
              Where a.state = "CA"
              Order By a.city Select a
For Each author In authors
    'do something with the author type here
Next
```

这提供了一种更自然的查询服务的方式，无论请求是使用 JSON、Atom 还是 HTTP 发送。

添加一个新的 Windows 窗体应用程序作为数据服务的客户端，并向项目添加服务引用。图 12-41 显示了一个可能的用户界面。在这种情况下，左侧的列表框将填充作者。选择作者后，您可以使用右侧的字段编辑属性，也可以清除字段以创建新作者（请参见图 12-42）。

![](img/855329d412afe94041d9d66af91073f1_545_0.png)

![](img/855329d412afe94041d9d66af91073f1_545_1.png)

```
Imports System.Data.Services.Client
Imports SimpleDataServiceClient.PubService

Public Class MainForm

    'update this to match your service
    Dim ServiceUri As Uri = New Uri("http://localhost:49233/PubsService.svc")
    Dim isNew As Boolean = True
    Dim IsDirty As Boolean = False

    Dim context As PubEntities

    Private Sub MainForm_Load(ByVal sender As Object,
                              ByVal e As System.EventArgs) Handles Me.Load
context = New PubEntities(ServiceUri)

InitializeList()
End Sub

Private Sub RefreshButton_Click(ByVal sender As System.Object,
ByVal e As System.EventArgs) Handles RefreshButton.Click
'retrieve the list of authors
'and updates the list
InitializeList()
End Sub

Private Sub InitializeList()
Me.AuthorsList.Items.Clear()

Dim authors = From a In context.authors
Where a.state = "CA"
Order By a.city Select a

For Each author In authors
Me.AuthorsList.Items.Add(author)
Next
End Sub

Private Sub ClearButton_Click(ByVal sender As System.Object,
ByVal e As System.EventArgs) Handles ClearButton.Click
isNew = True
Au_fnameTextBox.Text = String.Empty
Au_lnameTextBox.Text = String.Empty
PhoneTextBox.Text = String.Empty
AddressTextBox.Text = String.Empty
CityTextBox.Text = String.Empty
StateTextBox.Text = String.Empty
ZipTextBox.Text = String.Empty
ContractCheckBox.Checked = False
End Sub

Private Sub Field_TextChanged(ByVal sender As Object,
ByVal e As System.EventArgs) _
Handles ZipTextBox.TextChanged, _
StateTextBox.TextChanged, _
PhoneTextBox.TextChanged, _
AddressTextBox.TextChanged, _
CityTextBox.TextChanged, _
Au_lnameTextBox.TextChanged, _
Au_fnameTextBox.TextChanged
isDirty = True
End Sub

Private Sub SaveButton_Click(ByVal sender As System.Object,
ByVal e As System.EventArgs) Handles SaveButton.Click
Dim selectedAuthor As author = Nothing

If isNew Then
'saving a new entity
selectedAuthor = New author
ElseIf isDirty Then
'updating an existing entity
selectedAuthor = Me.AuthorsList.SelectedItem
End If
'update fields
With selectedAuthor
    .au_id = .Au_IdTextBox.Text
    .au_fname = .Au_FnameTextBox.Text
    .au_lname = .Au_lnameTextBox.Text
    .phone = .PhoneTextBox.Text
    .address = .AddressTextBox.Text
    .city = .CityTextBox.Text
    .state = .StateTextBox.Text
    .zip = .ZipTextBox.Text
    .contract = .ContractCheckBox.Checked
End With
If isNew Then
    If Not AddAuthors(selectedAuthor)
    ElseIf isDirty Then
        context.UpdateObject(selectedAuthor)
    End If
End If
context.SaveChanges()
isNew = False
isDirty = False
End Sub

Private Sub AuthorsList_SelectedIndexChanged(ByVal sender As System.Object,
    ByVal e As System.EventArgs) _
    Handles AuthorsList.SelectedIndexChanged

    'fill fields
    Dim SelectedAuthor As author
    SelectedAuthor = Me.AuthorsList.SelectedItem(author)
    With SelectedAuthor
        .Au_IdTextBox.Text = .au_id
        .Au_FnameTextBox.Text = .au_fname
        .Au_lnameTextBox.Text = .au_lname
        .PhoneTextBox.Text = .phone
        .AddressTextBox.Text = .address
        .CityTextBox.Text = .city
        .StateTextBox.Text = .state
        .ZipTextBox.Text = .zip
        .ContractCheckBox.Checked = .contract
    End With
    isNew = False
End Sub
End Class
```

来自 SimpleDataService 的代码片段

前面的大部分代码应该都相当自解释。不过，有两个例程可能需要解释。

InitializeList 例程是一个简单的 LINQ 查询，用于检索作者列表。然后它将作者添加到列表框中。列表框的 DisplayMember 设置为姓氏字段 (au_lname)，而 ValueMember 设置为键 (au_id)。

SaveButton 代码分为三个逻辑部分。首先，您必须确定要保存的作者。这可能是现有作者，也可能是新作者，isNew 和 isDirty 标志用于确定这是插入还是更新。接下来，将字段设置为新值。最后，奇迹发生了：如果执行插入操作，代理方法 AddAuthors 用于将新作者添加到列表中，而 UpdateObject 用于标记更新。我们本可以在此处进行多种更改，上下文会跟踪这些更改。一旦调用 SaveChanges 方法，它们就会被发送到服务器。

使用 SaveChangesOptions 枚举调用 SaveChanges 时，有几个选项可用。默认情况下，每个请求都单独发送。如果发生错误，保存将失败，但已经发生的任何保存都会保留。如果使用 ContinueOnError 选项，DS 将继续保存项目。您可以使用 SaveChanges 方法的返回值来确定每个更新的结果。或者，SaveChangesOptions.Batch 将在单个 ChangeSet 中发送所有请求。虽然从技术上讲不是事务，但 ChangeSet 的行为类似：要么所有更新都会发生，要么都不会发生。同样，SaveChanges 方法的返回值将标识错误发生的位置。

## 摘要

将 SQL Server Compact 添加到 SQL 家族中，为您提供了一个新的但熟悉的数据存储位置。与其创建另一个 XML 文件来存储少量数据，不如利用 SQL Server 强大的存储和查询功能。此外，当您将其与 Sync Framework 结合使用时，断开连接和部分连接的应用程序变得非常易于创建和部署。SQL Server Compact 最有趣的功能之一是它完全有能力将代码移入数据库。通过将公共语言运行时 (CLR) 与 SQL Server 集成，开发人员在创建数据访问代码时现在可以在 T-SQL 和 Visual Basic 之间进行选择。

虽然让数据库运行 Visual Basic 代码的影响可能有点令人不安，但在灵活性和强大功能方面获得的好处，可能正是某些应用程序所需要的。Visual Basic 提供了一些在使用 T-SQL 时通常不可用的工具，例如访问 .NET Framework 的类。虽然您只有在适当时才应该在存储过程和其他数据库结构中使用 Visual Basic，但在这些情况下，您可以显著提高数据库应用程序的可扩展性、性能和功能。

WCF 数据服务仍然是一项相对较新的技术，但它充满希望：使开发人员能够轻松地为其应用程序提供 Web 风格的 API。通过利用现有标准，它有望成为 Web 服务本应是的跨平台、易于使用的通信工具。

