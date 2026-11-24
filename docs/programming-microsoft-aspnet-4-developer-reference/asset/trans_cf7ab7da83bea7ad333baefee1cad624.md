
<tr>
    <td colspan="2">
        <i>要联系此客户，请致电 <b><%# Eval("Phone") %></b></i>
    </td>
</tr>
</ItemTemplate>

第一行包含两个单元格：一个用于公司名称，另一个用于国家/地区。第二行在单个单元格行中显示电话号码。绑定到 ListView 控件的每条记录都会呈现这两行。图 11-2 演示了以这种方式获得的标记。

![](img/d5885b58b7e505fdf2c39c12f41dce6f_504_0.png)

图 11-2 使用 ListView 控件构建的表格布局。

如图所示，表格项已应用一些极其简单的样式。特别是，<th> 标签和第二行的 <td> 标签已设置样式以显示底部边框。样式属性可以使用 CSS 样式或显式内联样式属性应用，如下所示。（再次说明，尽管 ASP.NET 支持内联样式，但它们被视为已弃用的技术。您应始终使用 CSS 类。）

```
<th style="border-bottom:solid 3px black;">Company</th>
```

在将这种灵活性与 GridView 控件进行比较时，GridView 控件提供许多免费功能，但在设计灵活性方面不如本示例灵活。要进行选择，您首先需要评估自己的需求，并在呈现灵活性与要实现的功能之间做出抉择。

## 为数据项使用替代呈现

ItemTemplate 是 ListView 控件中的必填项，指示用于每个绑定项的模板。AlternatingItemTemplate 属性可用于区分每隔一项，如图 11-3 所示。

![](img/d5885b58b7e505fdf2c39c12f41dce6f_505_0.png)

图 11-3 使用交替项模板构建的 ListView 控件表格布局。

大多数时候，交替项模板只是与常规项具有相同的布局，但样式不同。但是，只要能让用户满意，对模板的更改可以在任何程度上进行。以下代码为交替行使用了小缩进：

```
<AlternatingItemTemplate>
<tr>
<td>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<asp:Label runat="server" ID="lblCompany" Text='<%# Eval("CompanyName") %>' />
</td>
</tr>
<td>
    <asp:Label runat="server" ID="lblCountry" Text='<%# Eval("Country") %>' />
</td>
</tr>
<tr>
<td>
&nbsp;&nbsp;&nbsp;&nbsp;
<i>To contact this customer, please call <b><%# Eval("Phone") %></b></i>
</td>
</tr>
</AlternatingItemTemplate>
```

图 11-4 显示了结果。

![](img/d5885b58b7e505fdf2c39c12f41dce6f_506_0.png)

图 11-4 为交替项使用略有不同的布局。

## 反思表格布局

HTML 表格是 Web 拼图中必不可少但常被滥用的一部分。HTML 表格旨在呈现表格信息。而且它们在做这方面仍然很出色。因此，任何需要在网页中包含数据矩阵的开发人员使用 HTML 表格都是正确的。表格的问题在于，它们常被用于定义页面布局——而这并非其设计目的。

例如，使用 HTML 表格输出其内容的网格控件是完全可以接受的。使用 HTML 表格列出其内容的树视图控件则不太理想。ASP.NET 团队发布 CSS 适配器工具包绝非偶然，该工具包允许您更改某些控件的呈现引擎，使其本质上更加 CSS 友好。TreeView 只是可以使用该工具包修改其呈现样式的控件之一。

> **注意** 使用表格创建多列布局（这在当今大多数网站中仍然很常见）有许多显著缺点。表格需要大量代码（如果以声明方式创建表格，则是大量标签），这些代码与您打算通过表格显示的数据关系不大。编写这些代码既乏味又冗长，且难以维护。更糟糕的是，这会导致下载时间更长、浏览器呈现速度更慢（这是无线设备日益重要的一个因素）。此外，表格往往会混淆信息和布局，而不是迫使您将两者整齐分开，并且会导致内容的可访问性降低。

## 构建流式布局

Visual Studio 提供了一些用于处理 ListView 控件的功能。具体来说，将控件绑定到数据源后，Visual Studio 会查询数据源并为您生成一些模板。

## 总体布局定义

流式布局是您可以获得的最简单的布局。它只要求您定义一个容器（通常是 <div>），然后定义每条记录的标记。ListView 控件只需通过在唯一的 HTML 标签流中串联标记来组合生成的标记。不言而喻，生成的标记可以水平或垂直流动，具体取决于您使用的标签（块级或内联）以及应用的 CSS 样式。

如果您想要块级流式布局，则 LayoutTemplate 属性可能始终如下所示，简单明了：

```
<LayoutTemplate>
<div id="ListViewContent" runat="server">
<!-- your markup -->
</div>
</LayoutTemplate>
```

如果您选择 <span> 标签，则不会获得新块，而是获得一段与 ASP.NET 页面其余部分内联流动的标记。

请注意，在 ASP.NET 4 中，LayoutTemplate 是可选的。如果您只是将标记直接包装在 ItemTemplate 元素中，也可以获得相同的结果，如下所示：

```
<ItemTemplate>
    <!-- your markup -->
</ItemTemplate>
```

这种方法简化了 ListView 的定义，而不会牺牲编程能力和通用性。

## 项布局定义

图 11-1 展示了流式模板的一个很好示例。以下是另一个示例：

```
<ItemTemplate>
    <div class="border">
        <div ID="b">
            <asp:Label ID="IDLabel" runat="server" Text='<%# Eval("ID") %>' />
        </div>
        <br />
        <div>Company Name:</div>
        <asp:Label ID="CompanyNameLabel" runat="server"
            Text='<%# Eval("CompanyName") %>' />
        <br />
        <div>Contact Name:</div>
        <asp:Label ID="ContactNameLabel" runat="server"
            Text='<%# Eval("ContactName") %>' />
        <br />
        <div>Contact Title:</div>
        <asp:Label ID="ContactTitleLabel" runat="server"
            Text='<%# Eval("ContactTitle") %>' />
    </div>
</ItemTemplate>
```

<div> 标签通常会创建一个新的标记块并中断当前的 HTML 流。但是，如果为其指定 float:left CSS 样式，它将沿指定方向浮动。结果，标记块形成一个水平序列，当遇到浏览器窗口边缘时会换行到下一行。图 11-5 提供了预览。

> **注意** 在前面的 HTML 标记片段中，我使用了带有样式的 <span> 和 <div> 标签，还将 CSS 样式与用于控制页面外观的 HTML 标签（如 <b> 和 <br/>）混合在一起。这种方法显然值得商榷。我在代码片段中没有选择更精巧、纯 CSS 的代码，原因是为了清晰。通过阅读哪些 CSS 样式应用于哪些标签，您可以更轻松地理解图 11-5 中所示的输出。

![](img/d5885b58b7e505fdf2c39c12f41dce6f_509_0.png)

图 11-5 使用 float CSS 属性将 <div> 标签显示为水平序列。

## 构建平铺布局

诚然，图 11-5 的输出并不真正吸引人，尽管它包含一些元素，如果稍作改进，可能会产生更引人注目的结果。图 11-5 的输出显示水平流动并换行到下一行的标记块。但是，它们没有共同的周围布局。换句话说，这些块不是平铺的。要构建完美的平铺输出，您需要利用组模板。

## 对项进行分组

到目前为止，我们一直使用 ListView 控件为每个绑定记录重复项模板。GroupTemplate 属性在此呈现过程中添加了一个中间（且可选）步骤。当您指定组模板时，绑定记录的总数会被分成若干组，并且项模板会应用于每组中的记录。呈现一个组后，控件会移到下一个组。每组记录都可以有自己的特定模板——即组模板——并且可以在项和组之间插入分隔符。每组的大小如何确定？这必须是您指定的一个固定值。
