

"//page2.aspx");
Menu.Items[0].ChildItems.Add(new MenuItem("Ebene 1: Dritter Eintrag", "", "",
"//page2.aspx"));
...

注意：在提供的六个 Add 方法重载中，我们选择了直接指定导航 URL 的可能性。

如果您未指定导航 URL，可以在 MenuItemClick 事件中通过参数 e.Item 评估用户选择：

```
protected void Menu1_MenuItemClick(object sender, MenuEventArgs e)
{
    Label1.Text = e.Item.Value;
}
```

或者，您也可以输出直到当前菜单项的完整路径：

```
Label1.Text = e.Item.ValuePath;
```

注意：您当然也可以直接在 Visual Studio 的向导中创建一些菜单项，并在运行时对其进行补充。为此，请使用上下文菜单或 Items 属性。

## 测试

单击按钮后，应生成菜单：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1337_0.png)

垂直排列（Orientation 属性）时的外观：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1337_1.png)

## R463 在运行时更改浏览器标题

您可能在本章的众多示例中已经注意到浏览器那令人沮丧的标题栏：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1338_0.png)

通过 Page 对象的 Title 属性，您可以根据自己的意愿调整标题。

### 示例：显示系统时间：

```
protected void Button1_Click(object sender, EventArgs e)
{
    Page.Title = "Es ist jetzt " + System.DateTime.Now.ToString();
}
```

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1338_1.png)

## R464 在 Label 控件中实现换行

如果 Label 控件的功能乍看之下不够用，可以求助于 HTML 编程的工具箱。几乎所有 HTML 格式都可以这样用于 Label 的视觉设计。

### 示例：换行

```
Label1.Text = "Erste Zeile" + "<br>" +
                "Zweite Zeile" + "<br>" +
                "Dritte Zeile";
```

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1338_2.png)

### 示例：字体

```
Label.Text = "Erste Zeile" + "<br/><h1>" +
"Zweite Zeile" + "</h1><br/><h2>" +
"Dritte Zeile</h2>";
```

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1339_0.png)

### 示例：字符格式

```
Label.Text = "Erste Zeile" + "<br/><strong>" +
"Zweite Zeile" + "</strong><br/><i>" +
"Dritte Zeile</i>";
```

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1339_1.png)

## R465 在浏览器中显示 HTML 字符串

如果您的字符串包含 HTML 格式（例如各种标签），这些格式会被浏览器解释并显示。但这并非总是所期望的。相反，特殊字符不应以明文形式传输，而应使用相应的 HTML 编码。对于这两项任务，HttpUtility 对象提供了合适的辅助工具：

```
SYNTAX: HttpUtility.HtmlEncode(String)
```

```
SYNTAX: HttpUtility.HtmlDecode(String)
```

### 界面

一个 Web 窗体即可。

### 源代码

```
public partial class _Default : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
        Ein String mit HTML-Formatierungen und Sonderzeichen:
        string s = "<b>Änderungen</b> sind mit Drag & Drop möglich";
        Standarddarstellung im Browser:
        Response.Write("Normal: " + s + "<br>");
        HTML-Formatierungen werden kodiert, d.h., der Browser interpretiert diese nicht mehr als Steuerzeichen:
        Response.Write("Encode: " + HttpUtility.HtmlEncode(s) + "<br>");
        HTML-Konvertierung wird wieder rückgängig gemacht:
        Response.Write("Decode: " + HttpUtility.HtmlDecode(HttpUtility.HtmlEncode(s)) + "<br>");
    }
}
```

## 测试

浏览器中的输出：

```
Normal: Änderungen sind mit Drag & Drop möglich!
Encode: <b>Änderungen</b> sind mit Drag & Drop möglich!
Decode: Änderungen sind mit Drag & Drop möglich!
```

如果您仔细查看 HTML 页面的源代码，将找到相应的 HTML 控制代码（加粗突出显示）：

```
Normal: <b>Änderungen</b> sind mit Drag & Drop möglich!<br>
Encode: &lt;b&gt;Änderungen&lt;/b&gt; sind mit Drag &amp; Drop möglich!<br>
Decode: <b>Änderungen</b> sind mit Drag & Drop möglich!<br>
```

## R466 恢复浏览器滚动位置

在浏览较大的网页时，您可能已经注意到，例如单击按钮后，浏览器中的原始滚动位置不会恢复。这种行为不太用户友好，尤其是您可以用很少的努力提供相应的功能。

### 源代码

打开 Web.Config 文件并插入加粗突出显示的行：

```
<configuration xmlns="http://schemas.microsoft.com/.NetConfiguration/v2.0">
<connectionStrings/>
<system.web>
    <pages smartNavigation="true"/>
</system.web>
</configuration>
```

就这么简单！

## 测试

创建一个长网页并在底部添加一个按钮。使用上面分配的属性，单击按钮后应自动保持滚动位置。

## R467 列出子目录中的文件

如果您不想不断调整网页，那么对于下载页面来说，动态生成页面会非常有帮助。也就是说，您将所有相关文件复制到一个特定目录中，在调用 ASPX 页面时，会确定文件列表并在页面上（包括超链接）显示出来。

### 界面

创建一个新 Web 项目并添加一个 BulletedList 控件。除了图形显示外，它还具有通过 Value 属性预先定义超链接目标的优势。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1341_0.png)

将 BulletStyle 设置为 CustomImage，即可在超链接前显示可自由选择的图形。此外，必须将 DisplayMode 属性设置为 Hyperlink。

通过解决方案资源管理器为您的项目创建一个额外的子目录（例如 Downloads），并为测试将一些文件复制到其中：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1342_0.png)

### 源代码

```
using System.IO;

public partial class _Default : System.Web.UI.Page
{
    // Auslesen der Dateiliste und Erzeugen von Einträgen in der BulletedList:
    protected void Page_Load(object sender, EventArgs e)
    {
        DirectoryInfo dirInfo = new DirectoryInfo(Server.MapPath("downloads"));
        foreach (FileInfo fi in dirInfo.GetFiles("*.*"))
        {
            BulletedList.Items.Add(new ListItem(fi.Name, "./downloads/" + fi.Name));
        }
    }
}
```

## 测试

启动后将立即显示文件列表，单击应导致下载或查看相应文件（参见下图）。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1343_0.png)

## R468 为控件实现 MouseOver 效果

您将徒劳地寻找 MouseOver 或 MouseOut 的相应事件。原因很快找到，所需的服务器往返对于相应事件来说太慢了。然而，借助 JavaScript，这并非难事，如下面的小示例所示。

### 界面

将 Panel 和 Image 控件添加到 Web 窗体中。此外，在项目目录中保存两张不同的图形（我们将在运行时将它们插入 Image 中）。

### 源代码

```
public partial class _Default : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
        // Zuweisen der entsprechenden Attribute, achten Sie auf die Syntax, es handelt sich um Java-Script:
        // Farbänderung:
        Panel1.Attributes.Add("onmouseout", "this.style.backgroundColor='#8F8F8F'");
        Panel1.Attributes.Add("onmouseover", "this.style.backgroundColor='#7FFF00'");
        // Ändern der Grafik:
        Image1.Attributes.Add("onmouseout", "this.src='maus863.png'");
        Image1.Attributes.Add("onmouseover", "this.src='maus866.png'");
    }
}
```

## 测试

将鼠标移到 Panel 上时，背景颜色会更改：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1344_0.png)

将鼠标移到 Image 上时，显示的图形会更改：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1344_1.png)

## R469 在运行时生成服务器控件

并非在所有情况下，应用程序的最终外观在设计时就已确定。与 Windows 窗体一样，通常希望在运行时将控件添加到应用程序中，并动态地与事件方法关联。

我们的示例程序在运行时创建 10 个按钮，并将它们与一个共同的事件方法关联。

### 界面

将 PlaceHolder 控件和 ListBox 添加到 Web 窗体中：

