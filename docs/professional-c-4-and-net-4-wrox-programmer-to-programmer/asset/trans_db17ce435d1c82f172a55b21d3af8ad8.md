

| 控件 | 说明 |
| :--- | :--- |
| Substitution | 指定网页中不与其他输出一起缓存的部分。这是与 ASP.NET 缓存行为相关的高级主题，本书中您不会涉及此内容。 |
| Localize | 与 Literal 完全相同，但可使用项目资源来本地化文本，以指定为各种区域设置显示的文本。 |

## 数据 Web 服务器控件

数据 Web 服务器控件分为三种类型：

- 数据源控件（SqlDataSource、AccessDataSource、LinqDataSource、EntityDataSource、ObjectDataSource、XmlDataSource 和 SiteMapDataSource）
- 数据显示控件（GridView、DataList、DetailsView、FormView、ListView、Repeater 和 DataPager）
- 动态数据控件（DynamicControl 和 DynamicDataManager）

通常，您会在页面上放置一个（非可视的）数据源控件以链接到数据源；然后添加一个绑定到数据源控件的数据显示控件来显示该数据。某些更高级的数据显示控件（例如 GridView）还允许您编辑数据。

所有数据源控件都派生自 System.Web.UI.DataSource 或 System.Web.UI.HierarchicalDataSource。这些类公开了 GetView() 或 GetHierarchicalView() 等方法，以访问内部数据视图和皮肤功能。

下表描述了各种数据源控件。请注意，本节中关于属性的详细信息比其他部分少——主要是因为这些控件的配置最好通过图形界面或向导完成。在本章后面，您将看到其中一些控件的实际应用。

| 控件 | 说明 |
| :--- | :--- |
| SqlDataSource | 充当存储在 SQL Server 数据库中的数据的通道。通过将此控件放置在页面上，您可以使用数据显示控件来操作 SQL Server 数据。您将在本章后面看到此控件的实际应用。 |
| AccessDataSource | 类似于 SqlDataSource，但它适用于存储在 Microsoft Access 数据库中的数据。 |
| LinqDataSource | 此控件允许您操作 LINQ 启用的数据模型中的对象。 |
| EntityDataSource | 此控件允许您操作 ADO.NET 实体数据模型对象。 |
| ObjectDataSource | 此控件允许您操作存储在您创建的对象中的数据，这些对象可能分组在集合类中。这可以是向 ASP.NET 页面公开自定义对象模型的一种非常快速的方式。 |
| XmlDataSource | 使您能够绑定到 XML 数据。这在绑定到例如 TreeView 控件（导航控件之一）时效果良好。如果需要，您还可以使用此控件通过 XSL 样式表转换 XML 数据。 |
| SiteMapDataSource | 允许绑定到分层站点地图数据。有关更多信息，请参见第 44 章中关于导航 Web 服务器控件的部分。 |

下表显示了数据显示控件。有多种控件可供选择，以满足各种需求。有些控件的功能比其他控件更完善，但通常您可以选择简单的控件（例如，当您不需要编辑数据项时）。

| 控件 | 说明 |
| :--- | :--- |
| GridView | 以行的形式显示多个数据项（例如数据库中的行），每行都带有反映数据字段的列。通过操作此控件的属性，您可以选择、排序和编辑数据项。 |
| DataList | 显示多个数据项，您可以为每个项提供模板，以任意方式显示数据字段。与 GridView 类似，您可以选择、排序和编辑数据项。 |
| DetailsView | 以表格形式显示单个数据项，表格的每一行都与一个数据字段相关联。此控件使您能够添加、编辑和删除数据项。 |
| FormView | 使用模板显示单个数据项。与 DetailsView 类似，此控件使您能够添加、编辑和删除数据项。 |
| ListView | 类似于 DataList，但支持使用 DataPager 进行分页，并具有更多模板功能。 |
| Repeater | 类似于 DataList，但不具有选择或编辑功能。 |
| DataPager | 允许对 ListView 控件进行分页。 |
| Chart | 在图表中显示数据，例如条形图或饼图。本控件将在下一章中介绍。 |

动态数据控件在第 42 章中介绍。

## 验证 Web 服务器控件

验证控件提供了一种验证用户输入的方法，在大多数情况下，您根本不需要编写任何代码。每当发起回发时，每个验证控件都会检查其正在验证的控件，并相应地更改其 IsValid 属性。如果此属性为 false，则验证控件的用户输入验证失败。包含所有控件的页面也具有 IsValid 属性——如果任何验证控件将其版本的此属性设置为 false，则该属性也将为 false。您可以从服务器端代码检查此属性并采取相应措施。

验证控件还具有另一项功能。它们不仅在运行时验证控件，还可以向用户输出有用的提示。只需将 ErrorMessage 属性设置为所需文本，用户在尝试回发无效数据时就会看到该文本。

存储在 ErrorMessage 中的文本可以在验证控件所在位置输出，也可以在单独的位置输出，与页面上所有其他验证控件的消息一起显示。后一种行为是通过 ValidationSummary 控件实现的，该控件按需显示所有错误消息以及其他文本。

在支持该功能的浏览器中，这些控件甚至会生成客户端 JavaScript 函数以简化其验证行为。这意味着在某些情况下，甚至不会发生回发，因为验证控件在某些情况下可以阻止回发，并在不涉及服务器的情况下输出错误消息。

所有验证控件都继承自 BaseValidator，因此共享几个重要属性。也许最重要的是前面在本节中讨论过的 ErrorMessage 属性，其次是 ControlToValidate 属性。此属性指定正在验证的控件的编程 ID。另一个重要属性是 Display，它决定验证控件在页面上的定位方式（如果设置为 None），或在验证器位置。您还可以选择在不显示消息时也为其预留空间（将 Display 设置为 Static），或在需要时动态分配空间，这可能会略微移动页面内容（将 Display 设置为 Dynamic）。下表描述了验证控件。

| 控件 | 说明 |
| :--- | :--- |
| RequiredFieldValidator | 用于检查用户是否在 TextBox 等控件中输入了数据。 |
| CompareValidator | 用于检查输入的数据是否满足简单要求，通过使用 Operator 属性设置的运算符和 ValueToCompare 属性来验证。Operator 可以是 Equal、GreaterThan、GreaterThanEqual、LessThan、LessThanEqual、NotEqual 和 DataTypeCheck。DataTypeCheck 只是将 ValueToCompare 的数据类型与正在验证的控件中的数据进行比较。请注意，Operator 是字符串属性，但根据其设置被解释为不同的数据类型。要进一步控制比较，可以将 Type 属性设置为 Currency、Date、Double、Integer 或 String。 |
| RangeValidator | 验证控件中的数据是否介于 MaximumValue 和 MinimumValue 属性值之间。具有类似于 CompareValidator 的 Type 属性。 |
| RegularExpressionValidator | 基于存储在 ValidationExpression 中的正则表达式验证字段的内容。这对于已知序列（例如邮政编码、电话号码、IP 地址等）非常有用。 |
| CustomValidator | 用于使用自定义函数验证控件中的数据。ClientValidationFunction 用于指定用于验证控件的客户端函数（不幸的是，这意味着您不能使用 C#）。此函数应返回一个布尔值，指示验证是否成功。或者，您可以使用 ServerValidate 事件来指定用于验证的服务器端函数。此函数是一种工具事件类型处理程序，接收包含要验证的数据的字符串作为 Value 参数。如果验证成功，则返回 true，否则返回 false。 |
| DynamicValidator | 此验证控件用于为动态数据站点提供业务逻辑验证，在第 42 章中介绍。 |
| ValidationSummary | 显示所有设置了 ErrorMessage 的验证控件的验证错误。可以通过设置 DisplayMode（BulletList、List 或 SingleParagraph）和 HeaderText 属性来格式化显示。可以通过将 ShowSummary 设置为 false 来禁用显示，并通过将 ShowMessageBox 设置为 true 在弹出消息框中显示。 |

## 服务器控件事件预订示例

在本示例中，您将创建一个 Web 应用程序（即会议室预订工具）的框架。（与本书中的其他示例一样，您可以从 Wrox 网站 www.wrox.com 下载示例应用程序和代码。）最初，您将仅包含前端和简单的事件处理逻辑；稍后，您将使用 ADO.NET 和数据绑定扩展此示例，以包含服务器端业务逻辑。

您将要创建的 Web 窗体包含用户名、事件名称、会议室和与会者字段，以及一个用于选择日期的日历（在本示例中，您假设处理的是全天事件）。您将为除日历以外的所有字段包含验证控件，日历将在服务器端进行验证，并在未输入日期时提供默认日期。

为了进行用户界面（UI）测试，表单上还将有一个 Label 控件，您可以使用它来显示提交结果。

