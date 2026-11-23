

然后可以创建一个内容页面（带有 .aspx 扩展名），它定义了特定于单个页面的内容。内容页面和母版页通过 Page 指令中的属性相关联，以便 ASP.NET 可以将两个文件合并为一个 Web 页面并在浏览器中显示（参见图 22-1）。以下部分描述了如何实现此功能，从母版页开始。

## 创建母版页

第一步是创建一个最终将成为您母版页的模板。您可以使用任何文本编辑器（例如记事本）来构建母版页，但使用 Visual Studio 要容易得多。

随书附带的示例代码包含一个名为 MasterPages 的 Web 站点项目。我们将使用此项目来探索在 ASP.NET 中使用母版页。如果您希望跟随操作，请在解决方案资源管理器中右键单击项目，然后选择“添加新项”。在“添加新项”对话框中有一个选项可以向解决方案添加母版页，如图 22-2 所示。

![](img/855329d412afe94041d9d66af91073f1_795_0.png)

图 22-1

![](img/855329d412afe94041d9d66af91073f1_795_1.png)

图 22-2

创建母版页时可用的选项与创建标准 .aspx 页面时的选项非常相似。您可以创建内联母版页，也可以使用代码隐藏模型的母版页。如果您希望使用代码隐藏模型，请确保在对话框中选中“将代码放在单独的文件中”复选框——否则，保持空白。创建内联母版页会生成一个 .master 文件。使用代码隐藏模型会生成一个 .master 文件，此外还会生成一个 .master.vb 文件。示例项目中的母版页是使用内联模型创建的。您还可以通过选择“选择母版页”字段，将母版页嵌套在另一个母版页中。

母版页应构建为包含一个或多个 ContentPlaceHolder 控件。这些控件的内容将由关联的内容页面“填充”。母版页项模板包括两个占位符：一个用于页面的主内容，一个用于页面头部。

```
<%@ Master Language="VB" %>
<%DOCTYPE html PUBLIC ... >
<script runat="server">
</script>
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
<title><:Title>
<asp:ContentPlaceHolder id="head" runat="server">
</asp:ContentPlaceHolder>
</head>
<body>
<form id="form1" runat="server">
<div>
<asp:ContentPlaceHolder id="ContentPlaceHolder1" runat="server">
</asp:ContentPlaceHolder>
</div>
</form>
</body>
</html>
```

更新母版页，使其包含三个占位符控件。保留 head 标签内的现有控件。在 body 中，创建一个表格，并在其中包含另外两个占位符。修改后的母版页应类似于以下内容：

```
<%@ Master Language="VB" %>
<%DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<script runat="server">
</script>
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
<title><:Title>
<asp:ContentPlaceHolder id="head" runat="server">
</asp:ContentPlaceHolder>
</head>
<body>
<form id="form1" runat="server">
<div>
<table cellpadding="3" border="1">
<tr bgcolor="silver">
<td colspan="2"><h1>My Company Home Page</h1></td>
</tr>
<tr>
<td>
<asp:contentplaceholder id="ContentPlaceHolder1"
runat="server">
</asp:contentplaceholder>
</td>
<td>
<asp:contentplaceholder id="ContentPlaceHolder2"
runat="server">
</asp:contentplaceholder>
</td>
</tr>
<tr>
<td colspan="2">Copyright 2010 - My Company</td>
</tr>
</table>
</div>
</form>
</body>
</html>
```

来自 MasterPage.master 的代码片段

首先要注意的是页面顶部的 <%@ Master %> 指令，而不是标准的 <%@ Page %> 指令。这指定这是一个母版页，不能在浏览器中导航到。在此示例中，Master 指令仅使用 Language 属性，除此之外别无他物，但它还有许多其他属性可用于微调页面的行为。

其思路是像编写任何其他 .aspx 页面一样编写母版页。此母版页包含一个简单的表格和三个用于内容页面的区域。仅在这三个指定区域中，内容页面才被允许向动态创建的页面注入内容（如下文所示）。

使用母版页的好处在于，您不局限于在 IDE 的源视图中使用它们；Visual Studio 还允许您在设计视图中使用它们，如图 22-3 所示。在此视图中，您可以通过将控件拖放到设计图面上来使用母版页，就像使用任何典型的 .aspx 页面一样。

![](img/855329d412afe94041d9d66af91073f1_797_0.png)

## 创建内容页面

既然您已有母版页，现在可以开始创建与其关联的内容页面。要创建内容页面，请在解决方案资源管理器中右键单击解决方案，然后选择“添加新项”。选择 Web 窗体模板，并选中“选择母版页”复选框。示例项目中用于创建内容页面的设置如图 22-4 所示。单击“添加”按钮将弹出一个对话框，使您能够选择要与此新文件关联的母版页，如图 22-5 所示。

![](img/855329d412afe94041d9d66af91073f1_798_0.png)

图 22-4

![](img/855329d412afe94041d9d66af91073f1_798_1.png)

图 22-5

在此示例中，对话框中应只有一个可用的母版页，尽管在单个项目中可以拥有任意数量的母版页。选择 MasterPage.master 页面，然后单击“确定”。

创建的页面应为所选母版页中的每个 ContentPlaceHolder 控件都有一个 Content 控件：

```
<%@ Page Title="" Language="VB" MasterPageFile="~/MasterPage.master" %>
<script runat="server">
</script>
<asp:Content ID="Content1" ContentPlaceHolderID="head" Runat="Server">
</asp:Content>
<asp:Content ID="Content2" ContentPlaceHolderID="ContentPlaceHolder1" Runat="Server">
</asp:Content>
<asp:Content ID="Content3" ContentPlaceHolderID="ContentPlaceHolder2" Runat="Server">
</asp:Content>
```

此文件与典型的 .aspx 页面有很大不同。首先，没有默认的 HTML 代码、脚本标记和 DOCTYPE 声明。其次，请注意 Page 指令中添加了 MasterPageFile 属性。此新属性将与此内容页面一起使用的母版页关联起来。在此示例中，它是先前创建的 MasterPage.master 文件。

在 Visual Studio 的源视图中查看内容页面时，没有太多可展示的内容；母版页的真正威力可以在设计器中使用页面时体现出来，方法是切换到设计或拆分视图（参见图 22-6）。

![](img/855329d412afe94041d9d66af91073f1_799_0.png)

图 22-6

此视图向您显示整个模板以及可以包含服务器控件的两个内容区域。所有灰显区域均不可访问，不允许从内容页面进行任何更改，而可用区域允许您处理任何希望的内容类型。例如，您不仅可以在这些内容区域中放置原始文本，还可以添加通常会放入典型 .aspx 页面中的任何内容。示例应用程序中的页面包含下面所示的简单表单。如果您正在跟随操作，可以使用设计或源视图来构建类似的用户界面。如果要构建完全相同的界面，则需要从随书附带的示例代码中获取 wrox.jpg 文件，并将其放入项目中名为 Images 的文件夹。

```
<%@ Page Title="" Language="VB" MasterPageFile="~/MasterPage.master" %>
<script runat="server">
    Sub Button1_Click(ByVal sender As Object, ByVal e As System.EventArgs)
        Label1.Text = "Hello " & TextBox1.Text
    End Sub
</script>
<asp:Content ID="Content1" ContentPlaceHolderID="head" Runat="Server">
</asp:Content>
<asp:Content ID="Content2" ContentPlaceHolderID="ContentPlaceHolder1" Runat="Server">
    <div>Enter your name: <br />
        <asp:TextBox ID="TextBox1" Runat="server"></asp:TextBox><br />
        <asp:Button ID="Button1" Runat="server" Text="Submit" OnClick="Button1_Click" /><br />
        <br />
        <asp:Label ID="Label1" Runat="server"></asp:Label>
    </div>
</asp:Content>
<asp:Content ID="Content3" ContentPlaceHolderID="ContentPlaceHolder2" Runat="Server">
    <asp:Image ID="Image1" Runat="server" ImageUrl="~/Images/wrox.jpg" />
</asp:Content>
```

来自 Default.aspx 的代码片段

与典型的 .aspx 页面一样，您可以为内容页面创建所需的任何事件处理程序。此特定示例在最终用户提交表单时使用按钮单击事件。运行此示例将产生图 22-7 中所示的结果。

![](img/855329d412afe94041d9d66af91073f1_800_0.png)

