

```
mail.Host = "localhost";
mail.Send(msg);
}
```

## 备注

除了发送纯文本外，您还可以使用 ASP.NET 发送不同类型的文件。操作方式相同，只需使用 Add 方法将新创建的 MailAttachment 对象传递给 Attachments 集合即可。在构造函数中指定相应的文件名。

### 示例：发送文件 buch.doc

```
using System.Net;
...
private void Page_Load(object sender, System.EventArgs e)
{
    System.Net.Mail.SmtpClient mail = new System.Net.Mail.SmtpClient();
    System.Net.Mail.MailMessage msg = new System.Net.Mail.MailMessage(
        "testWeb.de",
        "doberenz@ido-buch.de");
    msg.Subject = "E-Mail-Test in ASP.NET";
    msg.Body = "Kein Text";
    msg.Attachments.Add(new System.Net.Mail.Attachment("c:\\buch.doc"));
    mail.Host = "localhost";
    mail.Send(msg);
}
```

## R459 使用 TreeView 显示目录树

自 ASP.NET 2.0 起便有了 TreeView 控件，用它来显示目录或目录结构，何尝不是再合适不过呢？

为了向您展示将 Windows Forms 应用程序移植到 ASP.NET 有多么简单，我们将把配方 R363 中的应用程序实现为 Web 应用程序。

### 界面

在 Web 窗体中添加一个 TreeView 和一个 BulletedList 组件。我们将使用后者来显示单个文件以及将其显示为超链接（请参阅运行时视图）。

TreeView 本身还需要配置：将 ExpandDepth 设置为 0，ImageSet 设置为 XPFileExplorer，ShowLines 设置为 True。

> 注意：向项目中添加一个名为 Downloads 的子目录，并将一些文件和目录复制到其中。

### 示例：插入的目录

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1331_0.png)

### 源代码

与 Windows Forms 版本相比，我们在下面以粗体突出了更改，某些更改仅是因为 Web 应用程序通常无法访问系统根目录而必要。

```
using System.IO;

public partial class _Default : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
        if (!IsPostBack)
        {

```

在这些变量中，我们存储 Web 的虚拟根目录：

```
string myRoot = Server.MapPath("//Downloads") + "\\";
TreeNode rootNode = new TreeNode("Downloads"); // Wurzelknoten erzeugen
```

由于我们显示的目录结构与实际文件系统不同，因此必须在 Value 值中存储物理路径：

```
rootNode.Value = myRoot;
TreeView1.Nodes.Add(rootNode);
addChildNodes(rootNode); // untergeordnete Ebene füllen und
}
```

添加子目录级别的节点：

```
private void addChildNodes(TreeNode dirNode)
{
    DirectoryInfo dir = new DirectoryInfo(dirNode.ValuePath);
    try
    {
        foreach (DirectoryInfo dirItem in dir.GetDirectories())
        {
            // Knoten für Unterverzeichnis hinzufügen:
            TreeNode newNode = new TreeNode(dirItem.Name);
            newNode.Value = dirItem.Name;
            dirNode.ChildNodes.Add(newNode);
            try
            {
                if (dirItem.GetDirectories().Length > 0)
                    newNode.ChildNodes.Add(new TreeNode("*"));
            }
            catch (Exception)
            {
            }
        }
    }
    catch (UnauthorizedAccessException err)
    {
    }
}
```

```
protected void TreeView1_TreeNodeExpanded(object sender, TreeNodeEventArgs e)
{
    if (e.Node.ChildNodes[0].Text == "*")
    {
        // falls es sich um einen Platzhalterknoten handelt
        e.Node.ChildNodes.Clear(); // Platzhalterknoten löschen
        addChildNodes(e.Node); // alle untergeordneten Knoten hinzufügen
    }
}
```

```
protected void TreeView1_SelectedNodeChanged(object sender, EventArgs e)
{
    DirectoryInfo dir = new DirectoryInfo(TreeView1.SelectedNode.ValuePath);
    BulletedList1.Items.Clear();
}
```

由于我们为 Web 使用虚拟根目录，因此生成超链接（Value 参数）需要更多工作：

```
foreach (FileInfo fi in dir.GetFiles())
{
    BulletedList1.Items.Add(new ListItem(fi.Name, "\\Downloads\\" +
    TreeView1.SelectedNode.Text + "\\" + fi.Name));
}
}
```

> 注意：查看与 Windows Forms 版本之间微小差异的人会发现，即使是稍微复杂一些的项目也可以轻松移植。

### 测试

启动后，您可以展开目录树并显示文件列表：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1333_0.png)

## R460 客户端脚本与服务器之间的数据交换

并非每个程序员都对服务器端编程的可能性完全满意。部分事情可以在客户端通过脚本（例如使用 JavaScript 进行输入验证）来实现。但是，如何以简单的方式在客户端编程和服务器端编程之间交换信息呢？

HiddenField 控件正是为此而设，我们将通过一个简单示例来演示。

### 界面

在 Web 窗体中添加一个 HiddenField 控件、一个按钮和一个标签。

### 源代码

通过按钮触发一个客户端事件，在该事件中更改 HiddenField 控件的值（Value）。为此，我们首先在 HTML 源代码视图中调整按钮的属性：

```
<asp:HiddenField ID="HiddenField1" runat="server"
OnValueChanged="HiddenField1_ValueChanged" Value="222" />
<asp:Button ID="Button1" runat="server" OnClientClick="myFunction();"
Text="HiddenField ändern" UseSubmitBehavior="False" /></td>
...
```

此外，我们还添加以下函数：

```
<script type="text/javascript">
<!--
function myFunction()
{
form1.HiddenField1.value = "abcdefghij";
}
-->
</script>
</body></html>
```

> 注意：这是在客户端执行的函数，因此是 JavaScript！

在服务器上，您可以通过 ValueChanged 事件（或在任何其他时间）方便地评估控件的 Value 值：

```
protected void HiddenField1_ValueChanged(object sender, EventArgs e)
{
Label1.Text = "Wert wurde durch Client geändert!";
}
```

### 测试

点击前：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1334_0.png)

点击后：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1335_0.png)

## R461 将文件上传到服务器

并非每种情况都需要大材小用。如果只是要上传几个文件，就不必立即使用 FTP 客户端。

FileUpload 控件正是为此目的而设计。其主要功能首先是通过对话框选择文件并显示相应的文件名。

> 注意：自版本 4.5 起，您才能上传多个文件，在这种情况下，请使用 AllowMultiple 属性或 PostedFiles 集合。

### 界面

在 Web 窗体中添加一个 FileUpload 控件、一个按钮（稍后用于触发实际上传）以及一个标签。

### 源代码

FileUpload 控件本身已具备文件选择的基本功能，但您需要通过另一个按钮来触发实际上传：

```
protected void Button1_Click(object sender, EventArgs e)
{
    if (FileUpload1.HasFile)
    {
        FileUpload1.SaveAs(Server.MapPath("Dateien\\") + FileUpload1.FileName);
        Label1.Text = FileUpload1.PostedFile.FileName + " erfolgreich gespeichert!";
    }
}
```

> 注意：目标路径（在此例中为 Dateien）必须为 ASP.NET 用户授予写入权限，且最大文件大小受到限制。

### 测试

选择一个文件，然后单击“开始”按钮启动上传：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1336_0.png)

## R462 动态生成 ASP.NET 菜单

您肯定知道可以通过向导相当方便地创建菜单。但并非在所有情况下，所有条目在设计时都已确定。

在本配方中，我们将向您展示如何在运行时创建菜单项并将其与事件方法关联。

### 界面

向 Web 窗体添加一个按钮、一个 Menu 控件以及一个标签。

### 源代码

在运行时，我们通过 Items 或 ChildItems 对象的 Add 方法创建新的菜单项：

```
public partial class _Default : System.Web.UI.Page {
    protected void Button_Click(object sender, EventArgs e)
    {
        Menu1.Items.Add(new MenuItem("Root-Item 1", "", "", "", "/page1.aspx"));
        Menu1.Items.Add(new MenuItem("Root-Item 2", "", "", "", "/page1.aspx"));
        Menu1.Items.Add(new MenuItem("Root-Item 3", "", "", "", "/page1.aspx"));
        Menu1.Items[0].ChildItems.Add(new MenuItem("Ebene 1: Erster Eintrag", "", "", "", "/page1.aspx"));
        Menu1.Items[0].ChildItems[0].ChildItems.Add(new MenuItem("Ebene 2: Erster Eintrag", "", "", "", "/page2.aspx"));
        Menu1.Items[0].ChildItems[0].ChildItems.Add(new MenuItem("Ebene 2: Zweiter Eintrag", "", "", "", "/page2.aspx"));
        Menu1.Items[0].ChildItems[0].ChildItems.Add(new MenuItem("Ebene 2: Dritter Eintrag", "", "", "", "/page2.aspx"));
        Menu1.Items[0].ChildItems.Add(new MenuItem("Ebene 1: Zweiter Eintrag", "", "", "", "/page2.aspx"));
```

