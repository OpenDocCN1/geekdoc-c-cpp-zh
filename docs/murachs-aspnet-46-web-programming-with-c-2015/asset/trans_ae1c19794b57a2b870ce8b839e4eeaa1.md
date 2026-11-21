

## 如何启用分页

分页是指 GridView 控件能够一次显示一页绑定数据，并显示分页控件，让用户选择接下来要显示哪一页数据的功能。如图 14-6 所示，GridView 控件只需将 AllowPaging 属性设置为 True，即可启用分页。

启用分页后，GridView 控件底部会显示一行额外的行来显示分页控件。如果需要，可以提供 PagerStyle 元素来控制此行的格式。在本图所示的示例中，pagerStyle 类被分配给 PagerStyle 元素。此类在每个页码的左侧添加空间。此外，PagerStyle 元素的 HorizontalAlign 属性可使分页控件居中。虽然你可能认为可以使用 CSS 类来居中控件，但由于 ASP.NET 为分页行呈现的 HTML 较为复杂，这可能很难实现。因此，在大多数情况下，你需要使用 PagerStyle 元素的属性（如此处所示）来格式化分页行。

与排序不同，GridView 控件不会将分页功能委托给底层数据源。然而，与排序类似，分页仅适用于处于 DataSet 模式的数据源。

在继续之前，你应该知道 Bootstrap 也包含一个提供分页功能的组件。虽然可以将此组件与 GridView 控件一起使用，但使其工作的过程可能比较复杂。有关更多信息，可以在线搜索“Bootstrap pagination with GridView”。

## 启用分页的 GridView 控件

| ID | 名称 | 类别 | 单价 | 库存 |
|---|---|---|---|---|
| arm01 | Freddie Arm | props | $20.95 | 200 |
| bats01 | Flying Bats | props | $69.99 | 25 |
| bl01 | Black Light | fx | $19.99 | 200 |
| cat01 | Deranged Cat | props | $19.99 | 45 |
| fog01 | Fog Machine | fx | $34.99 | 100 |
| fogj01 | Fog Juice (1qt) | fx | $9.99 | 500 |
| frank01 | Frankenstein | costumes | $39.99 | 100 |
| fred01 | Freddie | masks | $29.99 | 50 |
| head01 | Michael Head | props | $29.99 | 100 |
| head02 | Saw Head | props | $29.99 | 100 |
| | | | 1 2 3 | |

## 上述控件的 aspx 代码

```
<asp:GridView ID="GridView1" runat="server" AllowPaging="true"
AutoGenerateColumns="False" DataKeyNames="CategoryID"
DataSourceID="SqlDataSource1" UseAccessibleHeader="true"
CssClass="table table-bordered table-striped table-condensed"
OnPreRender="GridView1_PreRender">
<Columns>
<asp:BoundField DataField="ProductID" HeaderText="ID"
ReadOnly="True">
<ItemStyle CssClass="col-xs-1" /></asp:BoundField>
<asp:BoundField DataField="Name" HeaderText="Name">
<ItemStyle CssClass="col-xs-4" /></asp:BoundField>
<asp:BoundField DataField="CategoryID" HeaderText="Category">
<ItemStyle CssClass="col-xs-2" /></asp:BoundField>
<asp:BoundField DataField="UnitPrice" HeaderText="Unit Price"
DataFormatString="{0:c}">
<ItemStyle CssClass="col-xs-2 text-right" />
<HeaderStyle CssClass="text-right" />
</asp:BoundField>
<asp:BoundField DataField="OnHand" HeaderText="On Hand">
<ItemStyle CssClass="col-xs-2 text-right" />
<HeaderStyle CssClass="text-right" />
</asp:BoundField>
</Columns>
<PagerStyle CssClass="pagerStyle" HorizontalAlign="Center" />
</asp:GridView>
```

## 描述

- 若要启用分页，请将 AllowPaging 属性设置为 True。然后，添加 PagerStyle 元素以定义分页控件的外观。还可以添加 PagerSettings 元素（如下一图所示）来自定义分页的工作方式。
- 要使分页正常工作，数据源的 DataSourceMode 属性必须设置为 DataSet 模式（默认即为该模式）。

## 如何自定义分页

图 14-7 显示了如何自定义 GridView 控件的分页方式。首先，第一个表中的两个属性可让你启用分页并指定每页显示的数据行数。第二个属性的默认设置为 10。

你还可以通过在 GridView 控件的开始标记和结束标记之间包含 PagerSettings 元素来自定义分页区域的外观。然后，可以使用第二个表中的属性进行自定义。其中最重要的属性是 Mode，它决定分页区域中显示哪些按钮。例如，如果将 Mode 设置为 NextPrevious，则仅显示 Next 和 Previous 按钮。

如果为 Mode 属性指定 Numeric 或 NumericFirstLast，则分页区域中会显示单个页码，以便用户可以直接转到列出的任何页面。然后，可以使用 PageButtonCount 属性指定分页区域中应显示多少个页码。请注意，如果指定 NumericFirstLast，则仅当总页数超过 PageButtonCount 属性指定的值，且第一页或最后一页未显示时，才会显示第一个和最后一个按钮。

此表中的其余属性可让你控制各种按钮显示的文本或图像。默认情况下，First、Previous、Next 和 Last 按钮的值使用小于号和大于号，但示例显示了如何更改这些按钮的文本。

使用分页时，你应该知道，默认情况下，每次显示不同页面时都会检索数据源中的所有行。如果数据源包含大量行，这可能效率低下。因此，ASP.NET 4.5 向 GridView 控件添加了两个属性，可用于仅读取每页所需的行。

第一个属性 AllowCustomPaging 可让你启用自定义分页。然后，当用户单击分页控件以显示另一页数据时，应用程序可以响应 PageIndexChanging 事件。其中，此事件的事件处理程序必须将第二个新属性 VirtualItemCount 设置为数据源中的总行数。有关如何编写此事件处理程序的更多信息，请参阅在线帮助。

## 影响分页的 GridView 控件属性

| 属性 | 说明 |
|---|---|
| AllowPaging | 设置为 True 以启用分页。 |
| PageSize | 指定每页显示的行数。默认值为 10。 |

## PagerSettings 元素的属性

| 属性 | 说明 |
|---|---|
| Mode | 控制分页区域中显示哪些按钮。可以指定 NextPrevious、NextPreviousFirstLast、Numeric 或 NumericFirstLast。 |
| FirstPageText | 第一个页面按钮显示的文本。默认值为 &lt;lt;&lt;，显示为 <<。 |
| FirstPageImageUrl | 用于显示第一个页面按钮的图像文件的 URL。 |
| PreviousPageText | 上一页按钮显示的文本。默认值为 &lt;lt;，显示为 <。 |
| PreviousPageImageUrl | 用于显示上一页按钮的图像文件的 URL。 |
| NextPageText | 下一页按钮显示的文本。默认值为 &gt;gt;，显示为 >。 |
| NextPageImageUrl | 用于显示下一页按钮的图像文件的 URL。 |
| LastPageText | 最后一页按钮显示的文本。默认值为 &gt;gt;&gt;，显示为 >>。 |
| LastPageImageUrl | 用于显示最后一页按钮的图像文件的 URL。 |
| PageButtonCount | 如果 Mode 设置为 Numeric 或 NumericFirstLast，则要显示的页按钮数量。 |
| Position | 分页区域的位置。可以指定 Top、Bottom 或 TopAndBottom。 |
| Visible | 设置为 False 以隐藏分页控件。 |

## 示例

PagerSettings 元素

```
<PagerSettings Mode="NextPreviousFirstLast"
NextPageText="Next" PreviousPageText="Prev"
FirstPageText="First" LastPageText="Last" />
```

## 生成的分页区域

![](img/5cb033197cf93d63092d2de16fc45438_520_0.png)

## 描述

- 可以使用 GridView 元素的 PageSize 属性来指定每页显示的行数。
- 还可以添加 PagerSettings 元素来控制分页区域的外观。
- 默认情况下，每次显示不同页面时都会读取数据源中的所有行。为避免这种情况，可以使用 AllowCustomPaging 和 VirtualItemCount 属性。有关更多信息，请参阅在线帮助。

