

![](img/d5885b58b7e505fdf2c39c12f41dce6f_272_0.png)

图 6-4 新文件已上传到 Web 服务器并复制到目标文件夹。

> 注释 在 ASP.NET 之前，需要一个服务器端进程——发布接受器——在后台运行以处理 multipart/form-data 提交。在 ASP.NET 中，发布接受器的角色不再必要，因为它由 ASP.NET 运行时本身执行。

在服务器上，文件被停放在类型为 HttpPostedFile 的对象中，并保留在那里，直到被显式处理——例如，保存到磁盘或数据库。HttpPostedFile 对象提供属性和方法，用于获取单个文件的信息以及读取和保存文件。以下代码演示了如何将上传的文件保存到磁盘上的特定文件夹：

```csharp
<%@ Page Language="C#" %>
<%@ Import Namespace="System.IO" %>

<script runat="server">
    void UploadButton_Click(object sender, EventArgs e)
    {
        // *** ASSUME THE PATH EXISTS ***
        string savePath = @"c:\temp\uploaded files\ ";

        if (!Directory.Exists(savePath))
        {
            const string msg = "<h1>The upload path doesn't exist: {0}</h1>";
            UploadStatusLabel.InnerHtml = String.Format(msg, savePath);
            return;
        }

        // Verify that a file has been posted
        if (FileUpload1.PostedFile != null)
        {
            // Save the uploaded file to the specified path
            var fileName = Path.GetFileName(FileUpload1.Value);
            savePath += fileName;
            FileUpload1.PostedFile.SaveAs(savePath);

            // Notify the user of the name the file was saved under.
            UploadStatusLabel.InnerText = "File saved as: " + savePath;
        }
        else
        {
            // Notify the user that a file was not uploaded.
            UploadStatusLabel.InnerText = "No file specified.";
        }
    }
</script>
```

<html>
<head runat="server">
    <title>File Upload</title>
</head>
<body>
    <form runat="server">
        <h3>Select a file to upload:</h3>
        <hr />
        <b>File to upload:</b><br />
        <input type="file" id="FileUpload1" runat="server" />
        <br /><br />
        <input runat="server" id="UploadButton" type="submit"
            value="Upload" onserverclick="UploadButton_Click" />
        <hr />
        <span runat="server" id="UploadStatusLabel" />
    </form>
</body>
</html>

您还可以使用 HttpPostedFile 对象的 InputStream 属性在持久化或处理之前读取上传的数据。HtmlInputFile 控件还允许您限制可以上传到服务器的文件类型。您可以通过将 Accept 属性设置为逗号分隔的 MIME 类型列表来实现此操作。

> 注意 使用 SaveAs 方法时，应注意指定输出文件的完整路径。如果提供相对路径，ASP.NET 会尝试将文件放置在系统目录中。此做法可能导致“拒绝访问”错误。此外，请确保为 ASP.NET 用于存储文件的目录中的 ASP.NET 所用帐户提供写入权限。

ASP.NET 对上传数据量进行了一定程度的控制。配置文件中 <httpRuntime> 节的 maxRequestLength 属性设置了最大允许文件大小。当文件超过指定大小（默认为 4 MB）时，浏览器中会生成一个错误。上传大文件还可能因系统内存消耗过多而生成另一个运行时错误。最后，在托管场景中，如果无论配置如何仍然遇到问题，请检查 Web 服务器上的最大上传大小。

## HtmlImage 控件

HtmlImage 类是 ASP.NET 中 `` 标签的对应项。您可以使用它在服务器上配置图像的显示。可设置的参数包括图像大小、边框和替代文本。只有在向 `` 标签添加 `runat` 属性时，才会创建 `HtmlImage` 的实例。如果您只需在页面中显示图像，且图像不是动态确定或配置的，则无需使用 `HtmlImage` 控件，因为这会给页面增加不必要的开销。

以下代码片段演示了如何配置一个服务器端 `` 标签，用于显示基于运行时条件确定名称的图像：

```
theImg.Width = 100;
theImg.Height = 100;
theImg.Src = GetImageUrl(Request); // assume GetImageUrl is a method of yours
```

应使用 `HtmlImage` 控件以编程方式操作图像，以更改源文件、宽度和高度，或图像相对于其他页面元素的对齐方式。`HtmlImage` 控件的大多数属性都实现为字符串，包括 `Src`（图像的 URL）和 `Align`。`Align` 的可行值仅限于一小组单词，例如 `left`、`right`、`top` 等。这些单词本应更恰当地分组在自定义枚举类型中，从而提供强类型编程模型。如果您也这么认为，那么您就掌握了 HTML 控件与 Web 服务器控件之间差异的要点！HTML 控件只是镜像 HTML 标签；Web 控件试图通过利用 .NET Framework 的特性来提供更一致、更有效的编程接口。

## Literal 控件

Literal 控件是一种特殊的服务器控件，ASP.NET 在遇到不需要服务器端处理的纯文本时会创建并使用它。一般而言，ASP.NET 页面上下文中出现的所有内容都被视为控件。如果标记包含 `runat="server"` 属性，ASP.NET 会创建特定类的实例；否则，如果未指定 `runat` 属性，则文本会被编译为 `LiteralControl` 对象。Literal 控件是简单的文本容器，使用为其他服务器控件定义的相同编程接口添加到页面中或从页面中删除。

请注意，在两个连续服务器控件之间放置的每个字符序列（包括回车符）都会创建一个 Literal 控件。使用新行分隔不同的服务器控件以提高可读性，实际上会影响为提供页面而创建的服务器控件数量。将页面编写为没有回车符的单个字符串可产生最少数量的服务器控件。

## Web 控件

Web 控件定义在 System.Web.UI.WebControls 命名空间中，代表一种替代 HTML 服务器控件的方法。与 HTML 控件一样，Web 控件是由于 runat="server" 属性而“活”过来的服务器端组件。与 HTML 控件不同，Web 控件提供了一种对经典 HTML 属性和事件集进行重构的编程接口。因此，Web 控件在 API 设计中有时显得更加一致和抽象，功能更丰富，但它们仍然生成有效的标记。当托管在 .aspx 页面中时，Web 控件的特征是使用 asp 命名空间前缀。

在很大程度上，Web 控件和 HTML 控件重叠并生成几乎相同的标记，尽管它们通过不同的编程接口实现。例如，Web 控件命名空间定义了 TextBox 控件，并通过 <asp:textbox> 标签使其可用；同样，HTML 控件命名空间提供 HtmlInputText 控件，并将其声明为 <input> 标签。使用哪个大多是个人偏好问题；只有在少数情况下才会遇到轻微的功能差异。

### Web 控件的一般性

WebControl 类是所有 Web 控件继承的基类。WebControl 继承自 Control。该类定义了多个属性和方法，这些属性和方法由派生控件共享，但不一定实现。大多数属性和方法与控件的外观和感觉（字体、样式、颜色、CSS）相关，并受浏览器和 HTML 版本的影响。例如，虽然所有 Web 控件都提供定义边框的功能，但并非所有底层 HTML 标签都实际支持边框。

### Web 控件的属性

表 6-9 列出了 WebControl 类上可用的属性。

表 6-9 Web 控件的特定属性

| 属性 | 描述 |
| :--- | :--- |
| AccessKey | 获取或设置要按下的字母（与 Alt 键一起），以便在 Web 窗体中快速将焦点设置到控件。Internet Explorer 4.0 及更高版本支持此功能。 |
| Attributes | 获取与控件上的属性不对应的属性集合。以这种方式设置的属性将呈现为生成页面中的 HTML 属性。 |
| BackColor | 获取或设置 Web 控件的背景颜色。 |
| BorderColor | 获取或设置 Web 控件的边框颜色。 |
| BorderStyle | 获取或设置 Web 控件的边框样式。 |
| BorderWidth | 获取或设置 Web 控件的边框宽度。 |

