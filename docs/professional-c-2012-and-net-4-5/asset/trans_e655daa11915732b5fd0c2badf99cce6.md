

如果列处于可编辑模式，则改用 Text_Edit.ascx。对于编辑模式，控件文件名和基类型始终会添加 _Edit（代码文件 DynamicData/FieldTemplates/Text/Edit.ascx）：

```
<asp:TextBox ID="TextBox1" runat="server" Text='<%# FieldValueEditString %>'
CssClass="DDTextBox" /></asp:TextBox>
<asp:RequiredFieldValidator runat="server" ID="RequiredFieldValidator1"
CssClass="DDValidator" ControlToValidate="TextBox1" Display="Dynamic"
Enabled="false" />
<asp:RegularExpressionValidator runat="server" ID="RegularExpressionValidator1"
CssClass="DDValidator" ControlToValidate="TextBox1" Display="Dynamic"
Enabled="false" />
<asp:DynamicValidator runat="server" ID="DynamicValidator1" CssClass="DDControl"
ControlToValidate="TextBox1" Display="Dynamic" />
```

此处使用 TextBox 控件来呈现控件，使其可编辑，并组合使用三个验证控件（在需要时）提供验证功能。这些验证控件的具体工作方式由数据模型及其关联元数据决定。例如，非可空列会导致 RequiredFieldValidator 处于活动状态。DynamicValidator 控件与元数据属性一起使用，例如 StringLength，可用于设置字符串的最大允许长度。

此处显示代码隐藏文件 Text_Edit.ascx.cs 中的代码。

```
using System;
using System.Collections.Specialized;
using System.Web.DynamicData;
using System.Web.UI;

namespace DynamicDataSample
{
    public partial class Text_EditField : FieldTemplateUserControl
    {
        protected void Page_Load(object sender, EventArgs e)
        {
            if (Column.MaxLength < 20)
            {
                TextBox1.Columns = Column.MaxLength;
                TextBox1.ToolTip = Column.Description;
            }
            SetUpValidator(RequiredFieldValidator1);
            SetUpValidator(RegularExpressionValidator1);
            SetUpValidator(DynamicValidator1);
        }

        protected override void OnDataBinding(EventArgs e)
        {
            base.OnDataBinding(e);
            if (Column.MaxLength > 0)
            {
                TextBox1.MaxLength = Math.Max(FieldValueEditString.Length,
                Column.MaxLength);
            }
        }
    }
}
```

protected override void ExtractValues(OrderedDictionary dictionary)
{
    dictionary[Column.Name] = ConvertEditedValue(TextBox1.Text);
}

public override Control DataControl
{
    get
    {
        return TextBox1;
    }
}

现在考虑一些自定义模板和更改所用模板的示例。显示所有订单时，OrderDate 显示日期和时间，如图 42-6 所示。但是，仅设置了日期。对于表格标题，应将 OrderDate 和 OrderItems 标题更改为 Order Date 和 Order Items。

![](img/9fdff676649c44eb6299d9627f96c2c3_1391_0.png)

图 42-6

这些要求可以通过将元数据与 OrderMetadata 类一起使用来轻松实现。类似于在控制脚手架部分中将 CustomerMetadata 映射到 Customer 类型，Order 与 OrderMetadata 之间的映射也是以类似方式完成。使用以下代码片段（代码文件 OrderMetadata.cs），OrderMetadata 类型现在对 OrderDate 和 OrderItems 属性有一些特性。对这两个属性都应用了 DisplayName 特性。显示标题时使用此特性。对于 OrderDate，还应用了用于定义 DataType 的附加特性。DataType 特性将类型更改为 DataType.Date，以便在显示和编辑模式下仅显示日期（代码文件 OrderMetadata.cs）：

```
using System;
using System.ComponentModel;
using System.ComponentModel.DataAnnotations;
using System.Data.Objects.DataClasses;

namespace DynamicDataSample
{
    [ScaffoldTable(true)]
    public class OrderMetadata
    {
```

    [DisplayName("Order Date")]
    [DataType(DataType.Date)]
    public DateTime OrderDate { get; set; }

    [DisplayName("Order Items")]
    public EntityCollection<OrderItem> OrderItems { get; set; }
}
```

DataType 是一个枚举，定义了 Duration、EmailAddress、PhoneNumber、PostalCode、Url 以及许多其他定义，以允许不同的模板选择。

再次运行应用程序后，标题和订单日期会发生变化，如图 42-7 所示。

![](img/9fdff676649c44eb6299d9627f96c2c3_1392_0.png)

图 42-7

如果需要以不同的格式表示日期，例如使用长日期格式，则可以轻松创建自定义字段模板。虽然在按原样创建项目时，Date 类型（由 DataType 特性定义）不存在模板，但只需在 FieldTemplates 文件夹中将文件命名为 Date.ascx，即可轻松完成此操作。

以下代码片段（代码文件 Date.ascx）仅包含一个 Literal 控件：

```
<%@ Control Language="C#" AutoEventWireup="true" CodeBehind="Date.ascx.cs"
    Inherits="DynamicDataSample.DynamicData.FieldTemplates.DateField" %>
<asp:Literal runat="server" ID="Literal1" Text="<%# FieldValueString %>" />
```

使用代码隐藏文件（代码文件 Date.ascx.cs）重写了 FieldValueString 属性，以返回长日期格式字符串：

```
using System;
using System.Web.DynamicData;
using System.Web.UI;

namespace DynamicDataSample.DynamicData.FieldTemplates
{
    public partial class DateField : FieldTemplateUserControl
    {
        public override string FieldValueString
        {
            get
            {
                if (FieldValue == null) return null;
                DateTime date = (DateTime)FieldValue;
                return date.ToLongDateString();
            }
        }
        public override Control DataControl
        {
            get
            {
                return Literal1;
            }
        }
    }
}
```

再次运行应用程序后，将根据其名称（映射到类型）选择自定义模板。对于单个数据类型，应使用多个模板；可以使用 UIHint 特性来指定名称不同的模板。

## 配置路由

在处理动态数据网站时，需要掌握的最重要概念之一是：页面是根据操作生成的。操作是一种定义页面应如何响应（例如用户单击特定链接）的方式。默认情况下为您定义了四个页面操作：List、Details、Edit 和 Insert。

为动态数据网站定义的每个页面模板（也称为 *视图*）可以根据当前执行的操作以不同方式工作。网站的路由配置将操作与视图关联，并且每条路由可以选择按其应适用的表进行约束。例如，您可能会创建一个用于列出客户的新视图。该视图的工作方式可能与默认的 List.aspx 视图不同。要创建新视图，必须配置路由，以便使用正确的视图。

动态数据网站的默认路由在 Global.asax 中配置如下：

```
routes.Add(new DynamicDataRoute("{table}/{action}.aspx")
{
    Constraints = new PageRouteValueDictionary(
        new { action = "List|Details|Edit|Insert" }),
    Model = DefaultModel
});
```

这使用了前面章节中描述的路由框架；但是，此处路由使用 DynamicDataRoute 路由。该类派生自 Route，并为处理操作、视图和表提供专用功能。

您可以注意到，此代码中的路由包括表名和操作名——其中操作的值被约束为四个预定义的页面操作类型。以使用不同视图列出客户为例，您可以添加以下路由（在现有路由之前，否则现有路由将优先）：

```
routes.Add(new DynamicDataRoute("Customers/List.aspx")
{
    Table = "Customers",
    Action = PageAction.List,
    ViewName = "ListCustomers",
    Model = DefaultModel
});
```

