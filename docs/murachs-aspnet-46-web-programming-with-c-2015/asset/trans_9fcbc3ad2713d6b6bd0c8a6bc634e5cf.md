

## 典型的更新方法

```
public static int UpdateCategory(Category original_Category,
    Category category)
{
    string sql = "UPDATE Categories "
        + "SET ShortName = @ShortName, "
        + "LongName = @LongName "
        + "WHERE CategoryID = @Original_CategoryID "
        + "AND ShortName = @Original_ShortName "
        + "AND LongName = @Original_LongName";
    using (SqlConnection con = new SqlConnection(GetConnectionString())) {
        using (SqlCommand cmd = new SqlCommand(sql, con)) {
            cmd.Parameters.AddWithValue("ShortName", category.ShortName);
            cmd.Parameters.AddWithValue("LongName", category.LongName);
            cmd.Parameters.AddWithValue("original_CategoryID",
                original_Category.CategoryID);
            cmd.Parameters.AddWithValue("original_ShortName",
                original_Category.ShortName);
            cmd.Parameters.AddWithValue("original_LongName",
                original_Category.LongName);
            con.Open();
            return cmd.ExecuteNonQuery();
        }
    }
}
```

## 参数生成方式

- 调用插入或删除方法时，会生成一个业务类类型的参数并将其传递给该方法。方法中声明的参数可以使用任意名称。
- 如果未使用乐观并发，则在调用更新方法时，也会生成一个业务类类型的参数并将其传递给该方法。方法中声明的参数可以使用任意名称。
- 如果指定了乐观并发，则会生成两个参数并将其传递给更新方法。一个包含原始值，另一个包含新值。包含原始值的参数的名称必须与包含新值的参数的名称相同，并在其前加上 OldValuesParameterFormatString 属性指定的字符串。

## 业务类的要求

- 类必须提供无参数的构造函数。
- 类必须具有公共属性，其名称与从绑定控件传递给对象数据源的绑定字段的名称匹配。
- 公共属性必须同时具有 get 和 set 访问器。

## 描述

- 要正确设计更新、删除或插入方法，必须了解 ObjectDataSource 控件如何生成传递给这些方法的参数。

第三，每个绑定字段的属性必须同时包含 get 和 set 访问器。对象数据源使用 set 访问器根据从绑定控件传递给它的值来设置属性的值。数据访问类中的插入、更新和删除方法使用 get 访问器将属性的值分配给命令对象的参数。

一旦 ObjectDataSource 控件确定需要传递哪些参数，它就会使用反射来确定数据访问类是否具有接受所需参数的方法。如果有，则使用这些参数调用该方法。如果没有，则会引发异常。

你应该知道，不必将业务对象用作插入、更新和删除方法的参数。相反，可以为方法所需的每个绑定字段使用一个参数。不过，如果需要的字段不止几个，这种技术可能会比较麻烦。此外，更难确定对象数据源会生成哪些参数。使用 GridView 控件等绑定控件也更加困难，因为你必须手动输入要绑定的每个字段的名称。这是因为字段是在数据访问类中定义的，而不是直接在数据源中定义的。（使用业务对象时，数据源中会标识业务类，并且该类的属性可供绑定控件使用。）出于这些原因，最佳实践是尽可能使用业务对象。

## 如何使用特性标记数据访问类

图 17-11 展示了如何使用 C# 特性来标识数据访问类及其方法。如果你之前未使用过特性，它们只是一种为类、方法、属性等提供声明性信息的方式。虽然某些特性在运行时具有意义，但图中的特性是在设计时使用的。特别是，配置数据源向导使用这些特性来确定 Models 文件夹中哪些类是数据访问类，以及数据访问类中哪些方法是选择、插入、更新和删除方法。

不过请注意，你不需要使用这些特性。使用它们的唯一原因是帮助配置数据源向导识别数据访问类和方法。如果你没有使用这些特性标记数据访问类，仍然可以通过在向导的“选择业务对象”步骤中取消选中“仅显示数据组件”复选框来从向导访问它们（请参阅图 17-4）。

无论是否使用此处所示的特性，你都应该知道，数据访问类及其特性可能无法在配置数据源向导中正确显示。如果你刚刚创建了该类或对其进行了更改，则会出现这种情况。在这种情况下，可以按图 17-4 所述生成解决方案，以便类和方法能够正确显示。

## 用于标记数据访问类的特性

| 要将元素标记为... | 使用此特性... |
| :--- | :--- |
| 数据对象类 | [DataObject(true)] |
| Select 方法 | [DataObjectMethod(DataObjectMethodType.Select)] |
| Insert 方法 | [DataObjectMethod(DataObjectMethodType.Insert)] |
| Update 方法 | [DataObjectMethod(DataObjectMethodType.Update)] |
| Delete 方法 | [DataObjectMethod(DataObjectMethodType.Delete)] |

## 已标记的数据访问类

```
...
using System.Collections.Generic;
using System.Configuration;
using System.Data;
using System.Data.SqlClient;
using System.ComponentModel;

[DataObject(true)]
public static class CategoryDB
{
    [DataObjectMethod(DataObjectMethodType.Select)]
    public static List<Category> GetCategories()
    {
        List<Category> categoryList = new List<Category>();
        string sql = "SELECT CategoryID, ShortName, LongName "
            + "FROM Categories ORDER BY LongName";
        using (SqlConnection con = new SqlConnection(GetConnectionString())) {
            using (SqlCommand cmd = new SqlCommand(sql, con)) {
                con.Open();
                SqlDataReader dr = cmd.ExecuteReader();
                Category category;
                while (dr.Read()) {
                    category = new Category();
                    category.CategoryID = dr["CategoryID"].ToString();
                    category.ShortName = dr["ShortName"].ToString();
                    category.LongName = dr["LongName"].ToString();
                    categoryList.Add(category);
                }
                dr.Close();
            }
        }
        return categoryList;
    }
}
```

## 描述

- 可以使用 DataObject 和 DataObjectMethod 特性来标记数据访问类和方法。Visual Studio 使用这些特性来确定在配置数据源向导的下拉列表中列出哪些类和方法。
- DataObject 和 DataObjectMethod 特性存储在 System.ComponentModel 命名空间中。

## 类别维护应用程序

为了让你更好地了解如何使用对象数据源来更新、删除和插入数据，以下主题介绍了一个维护 Halloween 数据库中 Categories 表的应用程序。此应用程序是第 14 章中介绍的类别维护应用程序的一个变体。

## 设计

图 17-12 展示了此版本类别维护应用程序的设计。它使用 GridView 控件让用户更新和删除类别行，并使用 DetailsView 控件插入新类别行。GridView 和 DetailsView 控件都绑定到单个 ObjectDataSource 控件。但是，DetailsView 控件仅用于插入模式，因此不用于显示、更新或删除现有类别行。

此图中的表显示了 CategoryDB 类提供的公共方法。这四个方法提供选择、更新、删除和插入功能。由于所有这些方法都定义为静态，因此无需创建 CategoryDB 类的实例即可访问数据库。

## aspx 文件

图 17-13 的两部分显示了此应用程序的 Default.aspx 文件。在部分 1 中，你可以看到显示类别行的 GridView 控件的 aspx 代码。其 Columns 集合包括三个名为 CategoryID、ShortName 和 LongName 的 BoundField 列。

在部分 2 中，你可以看到 ObjectDataSource 控件的 aspx 代码。它将 CategoryDB 命名为数据访问类，将 Category 命名为业务类。它还提供了用于访问数据的选择、插入、更新和删除方法的名称。请注意，ConflictDetection 属性设置为 CompareAllValues，因此将使用乐观并发。当你查看此应用程序的 C# 代码时，你将看到一种使用对象数据源实现乐观并发的方法。还请注意，OnUpdated 和 OnDeleted 属性都指向同一个方法。当你查看 C# 代码时，你也将看到此方法的作用。

如你所见，仅为更新方法包含了参数。之所以包含这些参数，是因为更新方法需要两个参数：一个包含原始值的对象和一个包含新值的对象。由于如前所述，这些参数必须被赋予适当的名称，因此对象数据源必须包含指定这些名称的参数。相比之下，插入和删除方法中的参数名称可以随意指定，因此不必由对象数据源定义。

你还可以在部分 2 中看到 DetailsView 控件的 aspx 代码。在此处，DefaultMode 属性设置为 Insert，因此该控件始终以插入模式显示。

