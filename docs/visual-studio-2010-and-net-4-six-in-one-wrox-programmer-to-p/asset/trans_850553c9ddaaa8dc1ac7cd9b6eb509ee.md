

如果将所有这些技巧组合到单个页面中，您将得到图 19-5 所示的结果。

| 国家 (首都) | 打开网页 | 下一个国家 |
|---|---|---|
| Finland (Helsinki) | 打开网页 #1 | 下一个国家是 Greece |
| Greece (Athens) | 打开网页 #2 | 下一个国家是 Hungary |
| Hungary (Budapest) | 打开网页 #8 | 下一个国家是 Sweden |
| Sweden (Stockholm) | 打开网页 #12 | 下一个国家是 Slovakia |
| Slovakia (Bratislava) | 打开网页 #10 | 下一个国家是 United Kingdom |
| United Kingdom (London) | 打开网页 #11 | 下一个国家是 United States |
| United States (Washington, D.C.) | 打开网页 #12 | 下一个国家是未定义 |

图 19-5: 在模板中使用伪列的结果

## 在模板中运行代码

有时，声明性语法不足以表达所需的功能。在这种情况下，您别无选择，只能向模板添加一些代码。最常见的场景之一是根据 JavaScript 表达式的返回值来渲染或不渲染特定元素。sys:if 特性正是为此而生。

在之前的示例中，您了解了如何通过调用自定义函数（getNextCountry）在当前模板中显示下一条记录的值。使用 sys:if 特性，您可以在不使用外部函数的情况下实现相同的功能：

```
<span sys:if="$index + 1 != $context.data.length" />
The next country is ( ${context.data[$index + 1].Name} ).
</span>
```

代码文件 [3-AjaxLibrary/07-DataViewConditionals.htm] 可在 Wrox.com 下载

这里您可以看到如何使用 $index 和 $context 伪列来访问下一条记录。新增的部分是 sys:if 特性，它可以包含任意代码，每次渲染数据项时都会对其求值。如果将 sys:if 特性添加到 HTML 元素，则仅当指定的 JavaScript 表达式求值为 true 时，该标签才会被渲染。在此示例中，除了最后一条记录外，每条记录都会渲染一个 span。

另一个常见场景是仅针对第一条记录或在第一条记录之前渲染标签。以下代码片段在第一条记录之前渲染一个带有国家的下拉列表框和一个默认的“Select a country”项：

```
<select
class="sys-template"
sys:attach="dv"
dv:data="{ { countries } }">
<option sys:if="$index == 0" value="*" selected="selected">
Select a country
</option>
<option sys:value="{ { Code } }">{ { Name }}</option>
</select>
```

代码文件 [3-AjaxLibrary/07-DataViewConditionals.htm] 可在 Wrox.com 下载

sys:if 特性还可用于在数据项之间渲染分隔项。在以下示例中，列表项目符号被关闭，并在国家之间渲染一条水平线：

```
<ul
class="sys-template"
sys:attach="dv"
dv:data="{ { countries } }"
dv:list-style-type: none >
<li>
<hr sys:if="$index != 0" />
{ { Name }} ({ { Capital }})
</li>
</ul>
```

代码文件 [3-AjaxLibrary/07-DataViewConditionals.htm] 可在 Wrox.com 下载

图 19-6 显示了渲染后的页面。

![](img/82380937858cf194794c233587bd3c1e_907_0.png)

图 19-6: 使用条件表达式

尽管 sys:if 特性允许您执行任何代码，但其主要目的是允许您求值一个应返回 true 或 false 的表达式。如果您想在渲染项之前或之后执行一些自定义代码，可以在 sys:codebefore 和 sys:codeafter 特性中完成。

> sys:if、sys:codebefore 和 sys:codeafter 特性为模板引擎提供了极大的灵活性。但是，请小心，因为结果是声明性模板骨架与命令式代码混合在一起。

## 在模板中通过事件添加交互

您所见过的所有示例都只是为用户呈现数据，用户除了阅读之外别无他法。除了读取数据之外，用户最常执行的操作可能是选择一条记录，然后对其执行某些操作。幸运的是，DataView 控件原生支持用户事件和 Select 事件。

当用户单击模板渲染的 HTML 标签时，会引发事件。要指定命令名称，可以在要支持事件的任何 HTML 标签上使用 sys:command 特性。Select 命令受到特殊处理，因为它无需设置任何其他属性即可工作，并且 DataView 控件提供属性包装器方法来检索所选项。

在以下示例中，您可以看到之前的国家示例已重构，以便用户能够选择单个国家，然后单击“Get country details”链接，该链接会在弹出窗口中显示所选国家的其他信息，如图 19-7 所示。

![](img/82380937858cf194794c233587bd3c1e_908_0.png)

```
<body xmlns:sys="javascript:Sys" xmlns:dve="javascript:Sys.UI.DataView">
<ul
    id="countryList"
    class="sys-template"
    sys:attach="dv"
    dv:data="{ countries }"
    dv:itemtemplateindex="7"
    dv:selectedItemClass="selected">
    <li sys:command="Select" style="cursor: pointer">
        {{ Name }} ({{ Capital }})
    </li>
</ul>
<a href="*" onclick="getDetails()">Get country details</a>
</body>
```

- Austria (Vienna)
- Australia (Canberra)
- Brazil (Rio)
- Canada (Ottawa)
- Spain (Madrid)
- Finland (Helsinki)
- Greece (Athens)
- Hungary (Budapest)
- Ireland (Dublin)
- Sweden (Stockholm)
- Slovakia (Bratislava)
- United Kingdom (London)
- United States (Washington, D.C.)

网页消息

您选择了 #7，布达佩斯是匈牙利的首都。

确定

图 19-7: 在模板中处理事件

如您所见，使用的还是之前的同一个无序列表。唯一的区别是现在用户可以单击任何项来选择它。此可选择性功能通过 sys:command="Select" 特性添加到 li 元素，并使用 style 特性更改光标，以便为用户提供视觉提示。

如果在 selectedItemClass 属性中定义了类名，DataView 能够自动将 CSS 类添加到当前选中的元素。您可以使用此 CSS 类来突出显示所选数据项。请注意，即使将 sys:command 和 style 特性移动到模板内的子元素，selectedItemClass 也会添加到整个列表项。这意味着，尽管您可以从数据项的任何部分引发 Select 事件，但只能选择整个数据项，而不能选择其部分。

此代码还显示，您可以通过在 dv:initialSelectedIndex 属性中设置从零开始的索引来指定控件首次渲染时选中的项。

用户成功选择一条记录后，可以单击“Get country details”链接，该链接会调用 getDetails 自定义 JavaScript 函数。请注意，此函数在模板之外，并且由于未向函数传递自定义参数，因此必须从 DataView 查询选择信息。

以下代码片段显示了 getDetails 方法的实现：

```
function getDetails()
{
    var dv = $find("countryList");
    var country = dv.get_selectedData();
    var msg = String.format("You selected #{0}, {1} is the capital of {2}.",
        dv.get_selectedIndex(),
        country.Capital,
        country.Name);
    alert(msg);
}
```

代码文件 [3-AjaxLibrary/08-DataViewSelectCommand.htm] 可在 Wrox.com 下载

这里您可以看到如何使用 $find 函数通过指定包装 HTML 元素的唯一 ID 来获取现有 DataView 实例的引用。在 dv 变量中拥有 Sys.UI.DataView 实例后，您可以使用 get_ 命名约定通过其 getter 方法查询 selectedData 和 selectedIndex 属性。这些是可写属性。因此，通过调用它们的 set_ 方法，您可以更改 DataView 中的选择。

与服务器端控件一样，DataView 控件支持在单个数据项上定义多个命令。实现此功能的方式与您在服务器端习惯的方式相同。在控件级别声明一个通用事件处理程序方法；然后，在模板内引发事件时，指定命令名称和命令参数。这两个参数会传递给您的事件处理程序，并帮助您确定用户单击了位置。

以下代码片段显示了如何从单个数据项引发多个事件：

![](img/82380937858cf194794c233587bd3c1e_910_0.png)

```
<ul
 id="countryList"
 class="sys-template"
 sys:attach="dv"
 dv:data="{ countries }"
 dv:initialSelectedIndex="7"
 dv:selectedItemClass="selected"
 dv:oncommand="{ onCommand }">
 <li>
 <span sys:command="Select" style="cursor: pointer">
 { { Name }}
 </span>
 { { Capital }}
 <img
 style="cursor: pointer"
 sys:alt="{ 'Flag of ' + Name }"
 sys:src="{ './images/' + Code + '.gif' }"
 sys:command="ShowFlag"
 sys:commandarguments="{ $dataItem }" />
 </li>
 </ul>
 <img id="imgLargeFlag" />
```

代码文件 [3-AjaxLibrary/09-DataViewCustomCommand.htm] 可在 Wrox.com 下载

此代码渲染一个国家名称、首都和显示国家国旗的小图像的无序列表。sys:command 特性已添加到国家名称和图像，因此用户可以单击这些元素，但不能单击首都。当用户单击国家名称时，会引发内置 Select 命令。结果，所选列表项会使用 dv:selectedItemClass 属性中指定的 selected 类进行突出显示。

