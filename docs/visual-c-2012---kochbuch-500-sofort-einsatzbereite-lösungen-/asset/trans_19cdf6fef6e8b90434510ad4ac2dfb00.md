

在运行时由用户生成。我们不需要硬盘上的临时文件。

## 源代码 (用户控件)

首先创建一个名为 _Canvas.ascx_ 的新用户控件。

```csharp
using System.ComponentModel;
using System.Drawing;
using System.Drawing.Drawing2D;
using System.Drawing.Imaging;

public partial class Canvas : System.Web.UI.UserControl
{
    private Bitmap myBW;
}
```

我们对外的接口（属性 _Bitmap_）：

```csharp
public Bitmap Bitmap
{
    get
    {
        return (Bitmap) Session[String.Concat(this.UniqueID, "_Bitmap")];
    }
    set
    {
        Session[String.Concat(this.UniqueID, "_Bitmap")] = value;
    }
}
```

> **注意:** 如果上述调用看起来“很晦涩”：我们将传入的位图存储在一个 _Session_ 变量中，并也从中再次读取。

如果有人现在猜测我们使用 _Form_Load 进行图形输出，那就错了。虽然你可以在这里实现图形输出，但其周围的 HTML 页面将不复存在。原因：该事件发生得太早（在 HTML 页面呈现之前），并且仅返回一个图形 (_Response.End_)。

因此，我们重写控件的 _Render_ 方法：

```csharp
protected override void Render(HtmlTextWriter output)
{
```

我们确定周围页面的 URL：

```csharp
string myurl = Request.Url.ToString();
```

并从中构建一个查询字符串：

```csharp
myurl = String.Concat(myurl, "?", this.UniqueID, "=1").Replace(".", "%2E");
```

> **注意:** 属性 _this.UniqueID_ 返回控件的唯一标识符！

我们控件的唯一输出最初是以下行：

```csharp
output.Write("<img id='0' src='1'>", this.UniqueID, myurl);
```

该控件仅生成一个 img 标签，起初这并不特别有趣，更重要的是图形的来源：它是带有附加查询字符串的调用页面，我们将在后续对其进行求值。

为此，我们使用新控件的 OnInit 方法，必须重写它：

```csharp
protected override void OnInit(EventArgs e)
{

```

查询字符串是否与当前控件实例匹配？

```csharp
if (Request.Params[UniqueID] == null)
{

```

我们首先检查是否已有图形。为了避免不美观的效果，在疑问情况下我们返回一张小图形（1x1 像素）：

```csharp
if ((Session[String.Concat(this.UniqueID, "_Bitmap")] == null)
{
    myBMP = (Bitmap)Session[String.Concat(this.UniqueID, "_Bitmap")];
}
else
{
    myBMP = new Bitmap(1, 1);
}
Response.Clear();
```

转换为 GIF 并写回客户端：

```csharp
Response.ContentType = "image/gif";
myBMP.Save(Response.OutputStream, ImageFormat.Gif);
Response.End();
}
}
```

注意：你可以将 GIF 图形而不是位图保存在服务器上（Session），它比位图更小。但你则必须放弃否则可能的图形后处理。

## 源文本 (Default.aspx)

只需将我们的新 Canvas 控件从解决方案资源管理器拖到工作区。单击按钮时，我们将像在普通 Windows 窗体程序中一样生成位图：

```csharp
...
public partial class _Default : System.Web.UI.Page
{
protected void Button_Click(object sender, EventArgs e)
{

```

首先，我们生成所需大小的位图：

```csharp
Bitmap img = new Bitmap(400, 400);
```

用于位图的 Graphics 对象：

```csharp
Graphics g = Graphics.FromImage(img);
```

填充背景（否则为黑色）：

```csharp
g.FillRectangle(new SolidBrush(Color.White), new Rectangle(0, 0, 400, 400));
```

作为示例，我们输出一些文本：

```csharp
string s = "Gedrehter Text ...";
Font f;
g.TranslateTransform(img.Width / 2, img.Height / 2);
for (int i = 1; i < 25; i++)
{
    f = new Font("Arial", i);
    g.DrawString(s, f, Brushes.Black, i + 10, 0, StringFormat.GenericTypographic);
    g.RotateTransform(18);
}
Canvas1.Bitmap = img;
```

## 测试

启动程序并单击按钮：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1355_0.png)

稍加想象，你肯定还能想到许多针对新用户控件的应用可能性。

## R474 更改上传限制

默认设置下，出于安全原因，上传（例如使用 FileUpload 组件）限制为四兆字节的大小。若要取消此限制，必须更改 Web.Config。

### 示例：将上传限制提高到 16 MByte

```xml
<configuration>
  <appSettings>
  <connectionStrings/>
  <system.web>
    <httpRuntime maxRequestLength="16384"/>
  ...
```

## R475 使用 JavaScript 打印网页

你是否希望在 ASP.NET 页面上也提供打印功能？没问题，只需一行 JavaScript 代码即可实现此愿望。

### 界面

向 Web 窗体添加一个按钮，并使用以下内容定义其 OnClientClick 属性：

```javascript
javascript:window.print();
```

### 测试

单击按钮后，浏览器会自动弹出打印对话框，你只需选择所需的打印机即可：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1357_0.png)

## R476 将项目导出到 IIS

既然我们的应用程序已经运行良好，我们就要尝试最后一步：发布到真正的 Web 服务器。

提醒：此前我们一直使用 Visual Studio 的测试服务器，该服务器从第二台电脑已无法访问。

为导出我们的 Web 应用程序，Visual Studio 提供了一个专用工具，可通过菜单项“网站/复制网站”访问¹。

¹ 前提是你已创建 ASP.NET 网站项目。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1358_0.png)

在工具栏中单击 *连接* 按钮，并选择访问 Web 服务器的方式。我们在导出 Web 时保留本地运行的 IIS，并在那里创建一个新 Web 应用程序：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1358_1.png)

复制后，你可以调用 Internet Explorer 并测试对 Web 应用程序的访问。

## R477 避免 Cookie 问题

如果你（这并非完全牵强）遇到以下错误消息，

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1359_0.png)

那么你的示例中要么有拼写错误，要么你的浏览器/防火墙正在阻止 Cookie。

原因：会话需要客户端上的唯一标识符，默认情况下通过 Cookie 实现。如果客户端无法生成 Cookie（原因见上），则在第二个表单中将无法再读取会话对象中的数据，服务器直接缺少关联。

为此，MS 程序员想出了一个技巧。不使用本地 Cookie，而是将一个虚拟目录（会话 ID）插入 URL，其名称在相互链接的相对页面中会被浏览器自动反复插入。

但是，在此机制生效之前，你必须在 Web.config 中进行更改。请插入以下部分：

```xml
<configuration>
<appSettings/>
<system.web>
<compilation debug="true"/>
<sessionState mode="InProc" cookieless="true" timeout="20"/>
```

cookieless 属性的值很重要。保存 Web.config 文件，以便将更改应用到服务器。

重新启动应用程序后，Default.aspx 的地址栏应如下所示：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1359_1.png)

注意括号中存储的会话 ID。调用 *Details.aspx* 时，浏览器负责相应地扩展地址。这会自动发生，因为我们只为 *Details.aspx* 指定了相对路径。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1360_0.png)

这样，Cookie 或会话 ID 的小问题也就解决了。

## R478 编程 XML Web 服务

.NET 技术的突出功能还包括 Web 服务（Web Services）。

在本示例中，我们要将 R362 中的 Windows 窗体应用程序转换为分布式 Web 应用程序。为此，我们首先设计一个 Web 服务，它提供适合分析硬盘的方法（*GetDirectories*、*GetFiles*），并包含一些最初的简单处理功能（*DeleteFile*、*UploadFile*、*DownloadFile*）。

测试需要来自示例的 Web 服务客户端：

- R479 创建 Web 服务客户端

### 准备项目

启动 Visual Studio 后，选择 *文件/新建/网站*，然后选择 *ASP.NET Web 服务* 项目模板。本示例也保留默认设置“位置=文件系统”，并等待项目设置完成。

随后，删除已自动生成的 *Service.asmx* 和 *Service.cs*，创建一个名为 *FileCommander.asmx* 的新 Web 服务。

### 源代码

切换到 *FileCommander.cs*，对现有代码框架进行以下更改：

```csharp
using System.Web.Services;
using System.Web.Services.Protocols;
using System.IO;

[WebService(Namespace = "http://tempuri.org/")]
[WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
```

