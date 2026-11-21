

## 未来值应用程序的 Bootstrap 版本

现在你已经了解基本 Bootstrap 类的工作原理，可以查看你在图 3-14 中看到的未来值应用程序响应式版本的 aspx 代码和自定义 CSS 了。

## 应用程序的 aspx 代码

图 3-20 显示了未来值应用程序 Bootstrap 版本的 aspx 代码。页面的 head 元素以视口 meta 标签开头，随后是 Bootstrap 样式表和自定义样式表（site.css）的 link 标签。因为自定义样式表的 link 标签在 Bootstrap 样式表的 link 标签之后编写，所以它的样式可以覆盖或增强 Bootstrap 样式表中的样式。

接下来，两个 script 标签包含 jQuery 库和 Bootstrap 的 JavaScript 文件。因为 Bootstrap 使用 jQuery 库，所以它的 script 标签在 jQuery 库的 script 标签之后编写。

页面的 body 元素包含一个使用 container 类的 div 元素，因此页面居中且其宽度会调整到视口宽度。这个 div 元素包含一个 header 元素和一个 main 元素。header 元素使用 jumbotron 类，将其样式设置为带圆角的大灰色框。

header 元素内部是一个 img 元素和一个 h1 元素。img 元素使用类，使其具有圆角，并自动调整大小以适应视口。因为 h1 元素在使用 jumbotron 类的元素内部编写，所以默认情况下它的文本字体比普通 h1 元素更大。不过，如下一图所示，此应用程序的自定义样式表会覆盖此默认设置。

main 元素包含一个使用 form-horizontal 类的 form 元素。这使得标签和控件的并排布局成为可能。form 元素内部有五个使用 form-group 类的 div 元素。

第一个表单组包含每月投资标签和下拉列表。由于这是水平布局，标签使用 control-label 类进行样式设置。标签还使用 col-md-3 类，因此在桌面和大型桌面设备上跨越三列。下拉列表使用 form-control 类，在同时也使用 col-md-3 类的 div 元素内部编写。请注意，在此例中，可用的十二列中只使用了六列。这表明你不必使用全部十二列。

第二个和第三个表单组用于利率和年数。由于这两个组的代码几乎相同，此处仅显示利率组。它以一个标签和一个包含文本框的 div 元素开始，每个元素跨越三列。然后，包含文本框的 div 元素后面跟着另一个包含必填字段验证器和范围验证器的 div 元素。这个 div 元素跨越六列。请注意，文本框使用 form-control 类，验证器使用 text-danger 类，因此消息显示为红色。

## 未来值应用程序 head 和 body 的 aspx 代码

```
<head runat="server">
<title>Chapter 3: Future Value with Bootstrap</title>
<meta name="viewport" content="width=device-width, initial-scale=1" />
<link href="Content/bootstrap.min.css" rel="stylesheet" />
<link href="Content/site.css" rel="stylesheet" />
<script src="Scripts/jquery-1.9.1.min.js"></script>
<script src="Scripts/bootstrap.min.js"></script>
</head>
<body>
<div class="container">
<header class="jumbotron">
<img id="logo" alt="Murach logo" src="Images/MurachLogo.jpg"
class="img-rounded img-responsive" />
<h1>401K Future Value Calculator</h1>
</header>
<main><form id="form1" runat="server" class="form-horizontal">
<div class="form-group">
<label for="ddlMonthlyInvestment" class="control-label col-md-3">
Monthly Investment:</label>
<div class="col-md-3">
<asp:DropDownList ID="ddlMonthlyInvestment" runat="server"
CssClass="form-control"></asp:DropDownList ></div>
</div>
<div class="form-group">
<label for="txtInterestRate" class="control-label col-md-3">
Annual interest rate:</label>
<div class="col-md-3">
<asp:TextBox ID="txtInterestRate" runat="server"
CssClass="form-control">3.0</asp:TextBox></div>
<div class="col-md-6">
<asp:RequiredFieldValidator CssClass="text-danger"
<!--- rest of validator --> ></asp:RequiredFieldValidator>
<asp:RangeValidator CssClass="text-danger"
<!--- rest of validator --> </asp:RangeValidator></div>
</div>
<div class="form-group">
<!--- Number of years label, textbox, and validators -->
</div>
<div class="form-group">
<label for="lblFutureValue" class="control-label col-md-3">
Future Value:</label>
<div class="col-md-9">
<asp:Label ID="lblFutureValue" runat="server"
CssClass="text-info"></asp:Label></div>
</div>
<div class="form-group">
<div class="col-md-offset-3 col-md-9">
<asp:Button ID="btnCalculate" runat="server"
Text="Calculate" OnClick="btnCalculate_Click"
CssClass="btn btn-primary" />
<asp:Button ID="btnClear" runat="server" Text="Clear"
OnClick="btnClear_Click" CssClass="btn btn-primary"
CausesValidation="False" /></div>
</div>
</form></main>
</div>
</body>
```

第四个表单组包含显示未来值计算的标签。label 元素使用 control-label 类进行样式设置并跨越三列，而 label 服务器控件跨越九列并使用 text-info 类。第五个表单组包含 Calculate 和 Clear 按钮。请注意，包含这些按钮的 div 元素同时使用 col-md-offset-3 类和 col-md-9 类。偏移类将按钮向右移动三列，使它们与上一行中的控件对齐。然后，按钮使用 btn 和 btn-primary 类进行样式设置。请注意，小型和超小型设备未包含列类。这意味着在这些设备上，表单元素将全屏显示并垂直堆叠，如图 3-14 所示。

## 应用程序的自定义 CSS

由于 Bootstrap CSS 类数量众多且灵活，它们提供了 Web 应用程序所需的大部分样式。这就是为什么此应用程序的自定义样式表仅包含三个规则集，每个规则集包含一条规则。其余样式由 Bootstrap 完成。

此样式表中的第一个规则集选择分配给 jumbotron 类的元素内部的 h1 元素。该规则集中的唯一规则将 h1 元素的字体大小设置为基础字体大小的 250%。这会覆盖 Bootstrap 样式表定义的默认字体大小并使其变小。

第二个规则集通过添加边框来增强 Bootstrap container 类。相比之下，第三个规则集不覆盖或增强 Bootstrap 类。相反，该规则集导致 id 等于“lblFutureValue”的 label 元素以粗体文本显示。

自定义 Bootstrap 的首选方法是使用像这里所示的单独样式表。这样，如果你以后更换 Bootstrap 样式表以更改 Bootstrap 主题，就不会像直接将更改应用到 Bootstrap 样式表那样丢失自定义内容。你将在第 10 章了解更多关于 Bootstrap 主题的内容。

## 未来值应用程序的自定义样式表

```
.jumbotron h1 {
    font-size: 250%;
}

.container {
    border: 1px solid #cecece;
}

#lblFutureValue {
    font-weight: bold;
}
```

## 描述

- 你可以添加自己的 CSS 样式表来覆盖默认 Bootstrap 样式或添加新样式。
- 创建单独的样式表是对 Bootstrap 进行更改的首选方法。如果你改为更改 Bootstrap 样式表，那么在更换 Bootstrap 样式表以更改主题时，你将丢失更改。你将在第 10 章了解更多关于 Bootstrap 主题的内容。
- 在上面的自定义样式表中，jumbotron 中 h1 元素的默认字体大小被覆盖，并且向 Bootstrap container 类添加了边框。此外，显示未来值的 label 的字体粗细已更改为粗体。

