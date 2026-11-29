

你无法直接删除 Cookie，只需将“过期日期”设为过去的时间，并将 Cookie 再次传输到客户端：

```csharp
protected void Button1_Click(object sender, EventArgs e)
{
    if (Request.Cookies["FirstTime"] != null)
    {
        Request.Cookies["FirstTime"].Expires = DateTime.Now.AddDays(-1);
        Response.Cookies.Add(Request.Cookies["FirstTime"]);
    }
}
```

## 测试

首次调用时：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1299_0.png)

重新加载表单：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1299_1.png)

> 注意：示例能够正常工作的前提是浏览器允许存储 Cookie。如果浏览器禁止此操作，则示例可能无法正常工作。

你可以使用相应的浏览器查看 Cookie 的内容：

| 属性 | 值 |
|-------------|------|
| 名称 | FirstTime |
| 内容 | 29.11.2012 11:12:58 |
| 域 | localhost |
| 路径 | / |
| 发送对象 | 所有连接类型 |
| 脚本可访问 | 是 |
| 创建于 | 2012年11月29日星期四 11:12:58 |
| 过期于 | 2012年12月6日星期四 11:12:58 |
| 删除 | |

# R439 向客户端发送 HTML 输出

本章许多示例都广泛使用 Write 方法。除了输出简单文本外，你还可以通过它向客户端发送 HTML 标签等内容，就像使用编辑器编辑 HTML 文本一样。

一个专门的示例详细展示了其用法。

## 界面

仅使用标准网页，所有输出均在运行时生成。

## 源代码

向客户端发送各种输出：

```csharp
public partial class _Default : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
    }

Formatierungen realisieren:
Response.Write("<H1>überschrift 1</H1>");
Response.Write("<H2>überschrift 2</H2>");
Response.Write("<H3>überschrift 3</H3><br>");
Response.Write("Normaler Text, Normaler Text, Normaler Text, Normaler Text, Normaler Text<br>");

Einen Link in die Seite einfügen:
Response.Write("<A HREF=\"http://www.heise.de\">Ein Link zu Heise.de</A><br>");

Eine Grafik einfügen:
Response.Write("<img src=\"BlaueBerge.jpg\">");

Puffer lesen, d.h., alle ausstehenden Daten werden an den Client gesendet:
Response.Flush();
Response.Write("<br>");

Puffer deaktivieren (jetzt wird jede Write-Anweisung einzeln übertragen und vom Client dargestellt):
Response.BufferOutput = false;
```

> 注意：禁用缓冲时的行为取决于所使用的浏览器。例如，在处理表格时，可能需要先等到结束标签才会呈现表格。

```csharp
Response.Write("<br>");
```

```csharp
Ein paar Zeilen Text als Beispiel generieren:
for (int i = 0; i < 1000; i++)
{
    Response.Write(System.DateTime.Now.ToString());
    for (int x = 0; x < 180; x++)
        Response.Write(".");
    Zeilenende:
    Response.Write("<br>");
}
}
}
```

## 测试

格式化的文本显示：

```
# Überschrift 1

## Überschrift 2

### Überschrift 3

Normaler Text, Normaler Text, Normaler Text, Normaler Text

[Ein Link zu Heise](http://www.heise.de)
```

未缓冲的文本输出：

```
29.11.2012 11:17:18
29.11.2012 11:17:18
29.11.2012 11:17:18
29.11.2012 11:17:19
29.11.2012 11:17:19
29.11.2012 11:17:19
29.11.2012 11:17:19
29.11.2012 11:17:19
```

注意：请留意行首的时间信息。在缓冲输出中，时钟变化会慢得多。

# R440 向客户端发送图像/文件

与 Write 方法不同，你可以使用 WriteFile 将完整文件发送到客户端。只需传递文件名即可。在此之前，应先通过 ContentType 设置数据类型。

## 界面

仅一个 Web 窗体，另外向项目添加任意图形。

## 源代码

```csharp
public partial class _Default : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
        Response.ContentType = "image/jpeg";
        Response.WriteFile("BlaueBerge.jpg");
    }
}
```

## 测试

启动后，虽然地址栏显示 Default.aspx，但浏览器中仅显示图形（不显示 HTML 源代码）。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1302_0.png)

# R441 查询客户端 IP 地址

如果要记录客户端对网站的访问，需要客户端的 IP 地址。

## 界面

仅一个 Web 窗体。

## 源代码

```csharp
Client-Adresse und -Sprache abfragen:
public partial class _Default : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
        Response.Write("Adresse : " + Request.UserHostAddress + "<br>");
        for (int i = 0; i < Request.UserLanguages.Length; i++)
            Response.Write("Sprachen : " + Request.UserLanguages[i] + "<br>");
    }
}
```

## 测试

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1303_0.png)

# R442 统计用户的页面访问次数

可以借助会话变量在 Page_Load 事件代码中统计当前用户的页面访问次数。

## 界面

在 Web 窗体上仅放置一个按钮。

## 源代码

```csharp
public partial class _Default : System.Web.UI.Page
{

Fügen Sie dem Formular folgende Ereignisprozedur hinzu:
private void Page_Load(object sender, System.EventArgs e)
Die Seite wird zum wiederholten Mal aufgerufen:
if (Page.IsPostBack)
{
    Session["Count"] = (int)Session["Count"] + 1;
    Response.Write("Hallo, ich werde zum " + Session["Count"] + ". Mal aufgerufen!");
}

Die Seite wird zum ersten Mal aufgerufen:
else
{
    // Die Seite wird zum ersten Mal aufgerufen:
    Session["Count"] = 1;
    Response.Write("Hallo, ich werde zum ersten Mal aufgerufen!");
}
}
```

## 测试

多次单击按钮，以触发回发并再次调用页面：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1304_0.png)

...

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1304_1.png)

# R443 响应错误代码 404

你无疑对无数网站上那条臭名昭著的代码 404（页面未找到）错误信息记忆犹新。其原因通常是“时光流逝”，页面被重命名、移动或删除，导致 IIS 在访问这些页面时出现上述错误信息：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1305_0.png)

你可以通过集中式错误处理或对 Web.config 文件进行小范围扩展来解决此问题。

## 变体 1：显示替代错误页面

借助 Web.config，你可以定义一个替代页面，在以下情况时始终显示：

- 发生错误（基本前提），
- 未定义 ErrorPage，
- customErrors mode = "On"。

你可以直接在 Web.config 中进行设置

```xml
<customErrors defaultRedirect="~/Fehler.aspx" mode="On" />
```

或使用如下图所示的 ASP.NET 配置：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1306_0.png)

运行时发生错误时，ASP.NET 会自动切换到指定页面。此外，还会通过查询字符串传递“错误来源”：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1306_1.png)

```xml
<customErrors mode="On">
    <error statusCode="404" redirect="error.htm" />
</customErrors>
```

## 变体 2：集中式错误处理

首先向 Web 项目添加 Global.asax 文件，其中已预定义集中式事件例程。将以下语句添加到 Application_Error 事件处理程序中：

```csharp
<script runat="server">
    ...
    void Application_Error(object sender, EventArgs e)
    {
        Response.Write("Tja, da sind wir sprachlos, hier fehlt wohl eine Seite ...");
        Server.ClearError();
        ...
    }
</script>
```

**注意：** 使用 Server.ClearError 会永久删除错误，否则虽然会执行上述例程，但错误仍会继续发生。

现在启动应用程序并输入错误地址。此时浏览器中应显示我们的消息。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1307_0.png)

**注意：** 此变体的优势在于针对性错误处理，此外还可以保存错误代码，使应用程序恢复“无错误”状态。

# R444 临时禁用验证

遗憾的是，严格的验证也有其阴暗面。设想一种情况：用户中止对表单的输入。在 Windows 窗体应用程序中，你可能会立即想到上述中止或取消按钮。但在 Web 应用程序中，你会面临一个问题：每次单击按钮都会与服务器建立连接，而这不可避免地会导致此时多余的错误检查。

出于此原因，所有会自动触发与服务器连接的控件都具有 CausesValidation 属性（默认值 = True），可用于专门开启或关闭错误检查。因此，请将中止按钮的值设置为 False。

