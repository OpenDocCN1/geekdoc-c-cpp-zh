

## ProductDB 类

```
using System;
using System.Collections;
using System.Configuration;
using System.Data;
using System.Data.SqlClient;
using System.ComponentModel;

[DataObject(true)]
public static class ProductDB
{
    [DataObjectMethod(DataObjectMethodType.Select)]
    public static IEnumerable GetAllCategories()
    {
        SqlConnection con = new SqlConnection(GetConnectionString());
        string sel = "SELECT CategoryID, LongName "
            + "FROM Categories ORDER BY LongName";
        SqlCommand cmd = new SqlCommand(sel, con);
        con.Open();
        SqlDataReader dr = cmd.ExecuteReader();
        return dr;
    }

    [DataObjectMethod(DataObjectMethodType.Select)]
    public static IEnumerable GetProductsByCategory(string CategoryID)
    {
        SqlConnection con = new SqlConnection(GetConnectionString());
        string sel = "SELECT ProductID, Name, "
            + "UnitPrice, OnHand "
            + "FROM Products "
            + "WHERE CategoryID = @CategoryID "
            + "ORDER BY ProductID";
        SqlCommand cmd = new SqlCommand(sel, con);
        cmd.Parameters.AddWithValue("@CategoryID", CategoryID);
        con.Open();
        SqlDataReader dr = cmd.ExecuteReader();
        return dr;
    }

    private static string GetConnectionString()
    {
        return ConfigurationManager.ConnectionStrings
            ["HalloweenConnectionString"].ConnectionString;
    }
}
```

## 注意

- DataObject 和 DataObjectMethod 特性在图 17-11 中有描述。

## 如何创建数据访问类

使用对象数据源最具挑战性的方面是开发它们所需的数据访问类。因此，以下主题将解释如何设计和实现这些类。

## 如何设计数据访问类

如图 17-8 所示，ObjectDataSource 控件使用的数据访问类可以包含四种不同类型的方法，分别用于选择、插入、更新和删除数据。您可以为这些方法使用任何想要的方法名，并可以设计类，使其包含多个每种类型的方法。例如，前一图中使用的 ProductDB 类包含两个名为 GetAllCategories 和 GetProductsByCategory 的选择方法。

数据访问方法可以是静态方法或实例方法。如果将它们定义为实例方法，ObjectDataSource 控件会在调用方法前创建数据访问类的实例，并在方法执行后销毁该对象。要使此功能正常工作，数据访问类必须提供一个无参数构造函数。不过，在 C# 中，如果类没有构造函数，则默认提供一个无参数构造函数。

由于创建和销毁数据访问对象可能很耗时，我建议尽可能为选择、插入、更新和删除方法使用静态方法。这样，ObjectDataSource 控件在调用数据访问方法时就不必创建数据访问类的实例。

虽然您可以使用 SelectMethod、InsertMethod、UpdateMethod 和 DeleteMethod 特性来提供 ObjectDataSource 控件调用的方法名，但 ObjectDataSource 控件不会在运行时之前生成将传递给这些方法的参数。因此，ObjectDataSource 控件必须使用名为反射的 .NET 功能来确定方法调用是否包含正确的参数。它还使用反射来确定选择方法的返回类型。如下一图所示，这使您可以设计一个能以多种形式返回所选数据的选择方法。

如果您以前未遇到过反射，它是一个在运行时提供有关已编译类信息的 .NET 功能。例如，反射可以确定特定类提供哪些方法。此外，它可以确定每个方法需要哪些参数以及方法返回的类型。

### 数据访问类中的方法类型

| 方法类型 | 描述 |
| :--- | :--- |
| 选择 | 从数据库检索数据并将其作为 IEnumerable 对象返回。 |
| 插入 | 将一行数据插入底层数据库。新行的值通过一个或多个参数传递。 |
| 更新 | 更新底层数据库中一行的数据。更新行的值，以及用于实现乐观并发的任何值，通过一个或多个参数传递。 |
| 删除 | 从底层数据库删除一行。要删除的行的键（或多个键），以及用于实现乐观并发的任何值，通过一个或多个参数传递。 |

### 对象数据源如何确定调用哪个方法

- 用于选择、插入、更新和删除操作的方法名由 SelectMethod、InsertMethod、UpdateMethod 或 DeleteMethod 特性指定。
- ObjectDataSource 控件根据要插入、更新或删除的数据字段以及是否使用乐观并发，确定需要传递给数据访问类方法的参数。
- ObjectDataSource 控件使用反射来确定数据访问类提供的插入、更新和删除方法的参数签名。
- 在运行时，如果类不提供具有正确名称和参数的方法，将引发异常。

### 描述

- 数据访问类可以声明用于选择、插入、更新和删除数据的公共方法。这些方法可以是实例方法或静态方法。
- 您可以为选择、插入、更新和删除方法使用任何想要的方法名。
- 如果选择、插入、更新和删除方法是静态方法，则在不创建数据访问类实例的情况下使用这些方法。
- 如果选择、插入、更新和删除方法是实例方法，则每次数据访问操作都会创建并销毁数据访问类的实例。在这种情况下，数据访问类必须提供一个无参数构造函数。
- 您可以使用参数将选择条件或其他数据传递给选择、插入、更新和删除方法。有关与插入、更新和删除方法一起使用的参数的更多信息，请参见图 17-10。
- 反射是一个在运行时提供有关已编译类和方法信息的 .NET 功能。

## 如何创建选择方法

图 17-9 展示了如何设计和编写可与 ObjectDataSource 控件一起使用的选择方法。本图顶部的表格列出了选择方法可以返回的四种不同类型的值。最简单的是 IEnumerable 接口，它可以返回数据读取器或数据视图，因为 DataReader 和 DataView 类实现了 IEnumerable 接口。

IEnumerable 对象也可以是使用 C# 泛型功能创建的强类型集合。本图中的示例说明了这种技术。在此，选择方法首先创建一个 List<Category> 对象来存储 Category 对象列表。然后，为数据读取器检索的每一行创建一个 Category 对象。为此，将行的值分配给对象的属性。然后，将 Category 对象添加到 List<Category> 对象中。最后，关闭数据读取器和连接，并将 List<Category> 对象返回给对象数据源。

选择方法也可以返回 DataTable 或 DataSet 对象。由于数据集可以包含多个表，ObjectDataSource 控件仅使用数据集中的第一个表。因此，您必须设计选择方法，使数据集中的第一个表包含您要访问的数据。

返回数据集的主要优点是对象数据源可以缓存数据集。然后，要启用缓存，可以将 ObjectDataSource 控件的 EnableCaching 特性设置为 True。在这种情况下，选择方法仅在首次请求数据时调用。有关缓存的更多信息（其工作方式与 SqlDataSource 控件相同），请返回第 13 章。

您也可以将参数传递给选择方法。在这种情况下，ObjectDataSource 控件必须包含 SelectParameters 元素。如果使用“配置数据源”向导创建控件，则会自动添加此元素。然后，您可以创建一个 ControlParameter 元素，将参数绑定到下拉列表等控件。您在图 17-6 中看到了此示例。

