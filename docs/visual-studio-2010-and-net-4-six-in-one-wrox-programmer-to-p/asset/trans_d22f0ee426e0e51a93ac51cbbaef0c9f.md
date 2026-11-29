
| 属性 | 描述 |
|---|---|
| ThrobberID | 文件上传期间显示的控件的 ID。 |
| UploaderStyle | 控件的外观样式（传统或现代）。 |
| UploadingBackColor | 上传进行中时控件的背景颜色。默认值为白色。 |
| Width | 控件的宽度。 |

清单 20-14 中的控件使用多帧 GIF 图像来指示更新的进度。该图像通过 ThrobberID 属性绑定到 AsyncFileUpload 控件：

```
<asp:AsyncFileUpload ID="AsyncFileUpload1" runat="server" ...
ThrobberID="Throbber" ... />
<asp:Label ID="Throbber" runat="server" Style="display: none">
<img src="Images/UploaderIndicator.gif" align="absmiddle" alt="loading" />
</asp:Label>
```

onStartUpload、onUploadError 和 onUploadComplete JavaScript 函数与客户端事件属性相关联。您可以调用 args 事件参数的 get_fileName、get_errorMessage、get_contentType、get_length 和 get_path 方法来访问已上传文件的相应属性。例如，onUploadComplete 使用此方法来显示文件的相关信息：

```
function onUploadComplete(sender, args)
{
var fileName = args.get_fileName();
var contentType = args.get_contentType();
var text = fileName + " is uploaded.<br/>Size: " +
args.get_length() + " bytes";
if (contentType.length > 0)
{
text += ", content type: '" + contentType + "'.";
}
document.getElementById('StatusLabel').innerHTML = text;
}
```

图 20-14 显示了控件成功完成上传过程时如何显示文件信息的示例。

上传过程中出现任何问题时，onUploadError 客户端函数会显示状态，如图 20-15 所示。

![](img/82380937858cf194794c233587bd3c1e_972_0.png)

![](img/82380937858cf194794c233587bd3c1e_972_1.png)

图 20-14：文件已成功上传。

图 20-15：文件上传失败。

当文件上传成功完成时，AsyncFileUpload 控件会向页面发送回发。您可以响应此事件并保存文件，如清单 20-15 所示。

## 清单 20-15：AsyncFileUpload.aspx.cs

```
using System;
using System.IO;
using AjaxControlToolkit;

namespace AjaxControlToolkit.Samples
{
    public partial class AsyncFileUploadSample : System.Web.UI.Page
    {
        protected void Page_Load(object sender, EventArgs e)
        {
        }

        protected void AsyncFileUpload1_UploadedComplete(object sender,
            AsyncFileUploadEventArgs e)
        {
            if (AsyncFileUpload1.HasFile)
            {
                string strPath = MapPath("~/Uploads/") + Path.GetFileName(e.fileName);
                AsyncFileUpload1.SaveAs(strPath);
            }
        }
    }
}
```

代码文件 [AsyncFileUpload.aspx.cs] 可在 Wrox.com 上下载

> 虽然 AsyncFileUpload 控件非常易于使用，但它存在一些问题。文件上传后，无法清除文件上传控件的内容。无法取消上传或监控上传进度。选择文件后，上传会立即开始。它将文件存储在会话中。

## 编辑器控件

Ajax 控件工具包的编辑器控件（以前名为 HtmlEditor）提供丰富的编辑器功能，以便轻松创建和编辑 HTML 内容。使用编辑器，您可以使用许多格式化功能，包括字体、颜色、缩进、项目符号和编号列表、超链接以及更多功能。这些功能可以通过工具栏项和键盘快捷键访问。该控件提供生成的 HTML 标记视图和编辑文档的预览。

示例项目的 EditorSample.aspx 页面提供了使用编辑器控件的示例。您可以在编辑器中编辑内容，然后单击提交按钮将其发布回页面以显示内容。图 20-16 显示了此示例的运行情况。

![](img/82380937858cf194794c233587bd3c1e_974_0.png)

图 20-16：EditorSample.aspx 运行情况

尽管您可以看到带有工具栏和大量按钮的复杂 UI，但声明页面的源代码实际上非常简单，如清单 20-16 所示。

## 清单 20-16：EditorSample.aspx

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="EditorSample.aspx.cs"
   Inherits="ActControlSamples.EditorSample" %>

<%@ Register Assembly="AjaxControlToolkit"
   Namespace="AjaxControlToolkit.Toolkit.HTML.Editor"
   TagPrefix="asp" %>

<%@ Register Assembly="AjaxControlToolkit"
   Namespace="AjaxControlToolkit"
   TagPrefix="asp" %>

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
    "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title>Ajax Editor control sample</title>
</head>
<body style="font-family:verdana;font-size:12px">
    <form id="form1" runat="server">
        <asp:ToolkitScriptManager ID="ToolkitScriptManager1" runat="server" />
        <div>
            <asp:UpdatePanel ID="UpdatePanel1" runat="server">
                <ContentTemplate>
                    <p>Use the editor to create a text:</p>
                    <asp:Editor ID="Editor1" runat="server" />
                    <OnContentChanged="Editor1_ContentChanged" />
                    <asp:Label ID="ChangedLabel" runat="server" ForeColor="Red"
                        Text="The content has been changed since the last submit."
                        Visible="False" />
                    <br />
                    <br />
                    <asp:Button id="SubmitButton" runat="server"
                        Text="Submit:"
                        OnClick="SubmitButton_Click" />
                    <br />
                    <asp:Label ID="Literal1" runat="server" />
                    <p>The following text has been entered into the editor:</p>
                    <asp:Literal ID="EditorContentLiteral" runat="server" />
                </ContentTemplate>
            </asp:UpdatePanel>
        </div>
    </form>
</body>
</html>
```

代码文件 [EditorSample.aspx] 可在 Wrox.com 上下载

从代码中可以看出，将编辑器控件从工具箱拖到页面后，设置的唯一实际属性是 OnContentChanged。页面逻辑检查自上次提交以来内容是否已更改，并使用 ChangedLabel 控件在屏幕上发出信号。

UI 定义不仅简单，UI 背后的代码也同样简单，如清单 20-17 所示。

## 清单 20-17：EditorSample.aspx.cs

```
using System;

namespace ActControlSamples
{
    public partial class EditorSample : System.Web.UI.Page
    {
        protected void Page_Load(object sender, EventArgs e)
        {
        }

        protected void SubmitButton_Click(object sender, EventArgs e)
        {
            EditorContentLiteral.Text = Editor1.Content;
            var changed = Session["EditorContentChanged"];
            if (changed != null)
            {
                ChangedLabel.Visible = (bool)changed;
                Session["EditorContentChanged"] = false;
            }
        }

        protected void Editor1_ContentChanged(object sender, EventArgs e)
        {
            Session["EditorContentChanged"] = true;
        }
    }
}
```

代码文件 [EditorSample.aspx.cs] 可在 Wrox.com 上下载

该控件不需要任何特殊初始化，因此 Page_Load 方法为空。单击提交按钮导致页面发布回发时，会触发 SubmitButton_Click 和 Editor1_ContentChanged 方法。首先运行 Editor1_ContentChanged，然后运行 SubmitButton_Click。

编辑器的 HTML 内容通过 Content 属性访问。由于它是 HTML 字符串，您可以直接将其分配给 EditorContentLiteral 控件的 Text 属性。会话存储自上次提交以来内容是否已更改，并相应地设置 ChangedLabel 的可见性。

## 表 20-7：编辑器属性

| 属性 | 描述 |
| :--- | :--- |
| ActiveMode | 设置加载控件时使用的活动编辑面板（设计、HTML、预览）。默认值为设计。 |
| AutoFocus | 如果此标志设置为 true，则在初始加载或编辑面板更改时，编辑面板将获得焦点，并且光标设置在其内部（设计或 HTML 视图）。 |
| Content | 获取或设置编辑器的 HTML 内容。 |
| CssClass | 用于为编辑器定义自定义外观和感觉的 CSS 类重写。 |

