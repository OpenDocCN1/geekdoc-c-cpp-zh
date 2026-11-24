

与选择操作相比，更新操作更需要参数。要更新一条记录，你需要传递新值和一个或多个旧值，以确保定位到正确的要更新的记录，并考虑数据冲突的可能性。要删除一条记录，你需要通过匹配提供的主键参数来标识它。要指定输入参数，可以使用 UpdateParameters、InsertParameters 或 DeleteParameters 等命令集合。让我们先来看看更新/插入场景。

要更新现有记录或插入新记录，你需要传递新值。这可以通过两种方式之一实现——显式列出参数，或将所有参数聚合到一个包含一切的数据结构中。之前为 Save 和 Insert 所示的原型采用的是后一种方法。另一种可能是如下所示：

```
void Save(int id, string FirstName, string LastName, ...) ...
void Insert(string firstName, string lastName, ...)
```

只有当涉及的类型是简单类型（数字、字符串、日期）时，才可以使用命令参数集合。

要使 ObjectDataSource 控件接受 Employee 等自定义类，需要设置 DataObjectTypeName 属性：

```
<asp:ObjectDataSource ID="RowDataSource" runat="server"
TypeName="DAL.EmployeeRepository"
SelectMethod="Load"
UpdateMethod="Save"
DataObjectTypeName="DAL.Employee">
<SelectParameters>
<asp:ControlParameter Name="id" ControlID="Gridview1"
PropertyName="SelectedValue" />
</SelectParameters>
</asp:ObjectDataSource>
```

前面的 ObjectDataSource 控件通过 Save 方法保存行，该方法接受一个 Employee 对象。请注意，设置 DataObjectTypeName 属性时，UpdateParameters 集合将被忽略。ObjectDataSource 在执行操作前会实例化对象的默认实例，然后尝试使用绑定控件周围找到的任何匹配输入字段的值来填充其公共成员。由于此工作是通过反射执行的，因此绑定控件中的输入字段名称必须与 DataObjectTypeName 属性中对象公开的公共属性名称匹配。你必须了解的一个实际限制是：不能使用复杂数据类型定义 Employee 类，如下所示：

```
public class Employee {
public string LastName { get; set; }
public string FirstName { get; set; }
...
public Address HomeAddress {...}
}
```

表示单个值（示例中的字符串），LastName 和 FirstName 成员很有可能与绑定控件中的输入字段匹配。HomeAddress 成员则不然，它是使用 Address 等自定义聚合类型声明的。如果采用这种架构，Address 中的所有成员都将被忽略；任何相关信息都不会传递到 Save 方法，从而导致参数为 null。Address 数据结构中的所有成员都应成为 Employee 类的成员。

与插入操作不同，更新操作还需要一个主键值来唯一标识正在更新的记录。如果使用显式参数列表，只需在列表中追加一个额外参数来表示 ID，如下所示：

```
<asp:ObjectDataSource runat="server" ID="MyObjectSource"
 TypeName="DAL.SimpleBusinessObject"
 SelectMethod="GetEmployees"
 UpdateMethod="SetEmployee">
 <UpdateParameters>
   <asp:Parameter Name="employeeid" Type="Int32" />
   <asp:Parameter Name="firstname" Type="string" />
   <asp:Parameter Name="lastname" Type="string" />
   <asp:Parameter Name="country" Type="string" DefaultValue="null" />
 </UpdateParameters>
</asp:ObjectDataSource>
```

请注意，通过将 DefaultValue 属性设置为 null，可以使参数成为可选参数。然后，必须由实现更新的业务对象方法优雅地处理参数的 null 值。

设置主键的另一种方法是通过 GridView 和 DetailsView 控件的 DataKeyNames 属性。我将在此简要提及，并在接下来的两章中详细介绍：

```
<asp:GridView runat="server" ID="grid1"
 DataKeyNames="employeeid"
 DataSourceID="MyObjectSource"
 AutoGenerateEditButton="true">
 ...
</asp:GridView>
```

在绑定控件上设置 DataKeyNames 时，数据源控件会自动向更新和删除命令的参数列表中添加一个参数。参数的默认名称是 original_XXX，其中 XXX 代表 DataKeyNames 的值。为了使操作成功，方法（如果使用 SqlDataSource，则是 SQL 命令）必须处理同名参数。示例如下：

```
UPDATE employees SET lastname=@lastname
WHERE employeeid=@original_employeeid
```

可以通过 OldValuesParameterFormatString 属性随意更改键参数的名称格式。例如，将属性值设置为 '{0}' 将使以下命令可接受：

```
UPDATE employees SET lastname=@lastname
WHERE employeeid=@employeeid
```

在绑定控件上设置 DataKeyNames 属性（请注意，它不是数据源控件的属性）也是配置删除操作的最简单方法。事实上，对于删除操作，你不需要指定包含所有字段的完整记录；仅需提供键即可。

## 在运行时配置参数

将 ObjectDataSource 与 ASP.NET 定制控件（例如 GridView）一起使用时，大多数情况下绑定是完全自动的，你无需处理它。但是，如果需要，有一个后门可用于控制更新过程——Updating 事件：

```
protected void Updating(object sender,
 ObjectDataSourceMethodEventArgs e)
{
 var emp = e.InputParameters[0] as Employee;
 if (emp == null) return;
 emp.LastName = "WhosThisGuy";
}
```

该事件在更新操作执行之前触发。InputParameters 集合列出了正在传递给更新方法的参数。该集合是只读的，这意味着你无法添加或删除元素。但是，你可以修改正在传输的对象，如前面的代码片段所示。

出于任何原因，如果 ObjectDataSource 控件没有加载其方法执行更新所需的所有数据，此技术非常有用。删除和插入操作也可以采用类似的方法。

## 摘要

ASP.NET 数据绑定有三种形式：基于源的经典绑定、数据源控件和数据绑定表达式。数据绑定表达式的用途与其他两种绑定技术不同。表达式以声明方式使用，并在模板控件中使用。它们表示可绑定到任何属性的计算值。

旧的数据绑定模型（与 ASP.NET 1.x 引入的相同模型）保持完好，通过 DataSource 属性及少数其他相关属性将可枚举集合的数据绑定到控件。此外，多年来，一类新控件首次亮相——数据源控件。由于作为控件实现，数据源组件可以声明性地持久化到 Web 页面中，无需任何额外的代码工作。此外，数据源控件可以受益于页面基础设施的其他部分，例如视图状态和 ASP.NET 缓存。数据源控件接受参数，准备并执行命令，并返回结果（如果有）。命令包括典型的数据操作：选择、插入、更新、删除和总计数。

数据源控件最有趣的后果是与一些新数据绑定控件紧密集成。这些更智能的数据绑定控件（GridView、FormView、DetailsView）包含逻辑，可代表页面开发人员在适当的时间自动绑定，并且它们与底层数据源进行智能交互，从而大大减少了你需要编写的代码量。现有的数据绑定控件已扩展以支持数据源控件，但仅适用于选择操作。

数据源控件使声明式、无代码编程更容易，并且更有可能在现实中实现。但是，数据源控件只是工具，不一定是你需要完成的工作的合适工具。请根据具体情况自行判断。

在下一章中，我们将了解 ListView 控件——如果今天要从头重写 ASP.NET，这可能是你在 ASP.NET 中拥有的唯一数据绑定控件。

