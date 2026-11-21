

## The CategoryDB.cs 文件

```csharp
[DataObjectMethod(DataObjectMethodType.Delete)]
public static int DeleteCategory(Category category)
{
    int deleteCount = 0;
    string sql = "DELETE FROM Categories "
    + "WHERE CategoryID = @CategoryID "
    + "AND ShortName = @ShortName "
    + "AND LongName = @LongName";
    using (SqlConnection con = new SqlConnection(GetConnectionString())) {
    using (SqlCommand cmd = new SqlCommand(sql, con)) {
    cmd.Parameters.AddWithValue("CategoryID", category.CategoryID);
    cmd.Parameters.AddWithValue("ShortName", category.ShortName);
    cmd.Parameters.AddWithValue("LongName", category.LongName);
    con.Open();
    deleteCount = cmd.ExecuteNonQuery();
    }
    }
    return deleteCount;
}

[DataObjectMethod(DataObjectMethodType.Update)]
public static int UpdateCategory(Category original_Category,
    Category category)
{
    int updateCount = 0;
    string sql = "UPDATE Categories "
    + "SET ShortName = @ShortName, "
    + "LongName = @LongName "
    + "WHERE CategoryID = @original_CategoryID "
    + "AND ShortName = @original_ShortName "
    + "AND LongName = @original_LongName";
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
    updateCount = cmd.ExecuteNonQuery();
    }
    }
    return updateCount;
}
}
```

## 如何将分页和排序与对象数据源一起使用

当你使用对象数据源时，应该知道它不会自动为 GridView 和 ListView 等控件提供分页或排序功能。正因为如此，你需要设置对象数据源中用于分页和排序的属性，并在数据访问类中实现分页和排序。你还可以对代码隐藏文件进行调整，使排序运行得更顺畅。

### 如何配置用于分页和排序的 ObjectDataSource 控件

要创建提供分页功能的 ObjectDataSource 控件，需设置图 17-16 中显示的前四个属性。将 EnablePaging 属性设置为 True 后，即可为控件启用分页。随后，StartRowIndexParameterName 和 MaximumRowsParameterName 属性指定了数据访问类中 select 方法将使用的参数名称，用于确定方法返回哪些行。你将在图 17-18 中看到其工作示例。目前，只需意识到：当你使用分页控件在绑定控件中显示另一页数据时，绑定控件会将要分配给这两个参数的值传递给 ObjectDataSource 控件。

第四个属性 SelectCountMethod 用于命名数据访问类中返回 select 方法检索的总行数的方法。绑定到对象数据源的控件会使用此值来确定显示哪些分页控件。例如，如果绑定控件使用第一页、上一页、下一页和最后一页分页控件，则它能够确定何时显示第一页或最后一页，从而可以省略第一页和上一页或下一页和最后一页分页控件。这由本图顶部显示的 GridView 控件演示。在此示例中，显示的是第一页，因此未包含第一页和上一页分页控件。

本图中的最后一个属性 SortParameterName 提供了 select 方法中用于排序数据的参数名称。当用户单击提供排序功能的绑定控件中的列标题时，该控件会将排序表达式传递给对象数据源。例如，如果用户单击此处所示 GridView 控件中的 ID 标题，则排序表达式 "ProductID" 会被传递给对象数据源。如果用户再次单击此列标题，则排序表达式 "ProductID DESC" 会被传递给对象数据源。随后，对象数据源将排序表达式传递给 select 方法。

顺便说一句，如果你使用向导从提供分页或排序功能的数据访问类创建 ObjectDataSource 控件，应该知道向导会要求你定义 select 方法使用的参数。但是，由于这些参数由控件的属性标识，因此在显示“定义参数”步骤时，你可以直接单击“完成”。随后，你需要删除默认生成的参数。

## 提供分页和排序的 GridView 控件

![](img/5cb033197cf93d63092d2de16fc45438_652_0.png)

## 用于分页和排序的 ObjectDataSource 控件属性

| 属性 | 说明 |
|---|---|
| EnablePaging | 如果 ObjectDataSource 控件支持分页，则为 True。 |
| StartRowIndexParameterName | 数据访问类 select 方法中接收要检索的第一行索引的参数名称。 |
| MaximumRowsParameterName | 数据访问类 select 方法中接收要检索的最大行数的参数名称。 |
| SelectCountMethod | 数据访问类中返回 select 方法检索的总行数的公共方法名称。 |
| SortParameterName | 数据访问类 select 方法中用于排序数据的参数名称。 |

### 如何配置控件以进行分页

- 若将分页与绑定到对象数据源的 GridView 等控件一起使用，需设置上述 ObjectDataSource 控件的前四个属性。
- 当单击绑定控件上的分页控件时，要显示的起始行索引和要显示的最大行数会被传递给 ObjectDataSource 控件。随后，ObjectDataSource 控件将这些值传递给由控件的 StartRowIndexParameterName 和 MaximumRowsParameterName 属性指定的 select 方法参数。
- 除了检索要显示的行的 select 方法外，数据访问类还必须包含一个返回要检索的总行数的方法。该方法在 ObjectDataSource 控件的 SelectCountMethod 属性中命名，并由绑定控件用于确定显示哪些分页控件。

### 如何配置控件以进行排序

- 若将排序与绑定到对象数据源的控件一起使用，需设置 ObjectDataSource 控件的 SortParameterName 属性。
- 当单击绑定控件中提供排序功能的列的列标题时，该列的 SortExpression 属性值会被传递给 ObjectDataSource 控件，随后由它传递给由 SortParameterName 属性指定的 select 方法参数。

## 提供分页和排序的 aspx 文件

图 17-17 展示了你在上一图中看到的 GridView 控件的 aspx 代码，以及它绑定的 ObjectDataSource 控件。在此，你可以看到 GridView 控件的 AllowPaging 和 AllowSorting 属性均设置为 True。

此 GridView 控件还为其产品 ID、名称和类别 ID 列包含 SortExpression 属性。请注意，类别 ID 列的排序表达式包含两个列的名称。这样，此应用程序的工作方式将与第 14 章的产品列表应用程序完全相同。

为了使 ObjectDataSource 控件提供分页功能，其 EnablePaging 属性设置为 True。此外，其 StartRowIndexParameterName、MaximumRowsParameterName 和 SelectCountMethod 属性设置为适当的值。为了提供排序功能，其 SortParameterName 属性也已设置。

## 执行初始排序的代码隐藏文件

在许多情况下，与对象数据源关联的 select 方法将以排序后的序列返回数据。例如，图 17-15 中显示的用于检索类别维护应用程序类别的 select 方法按长名称对类别进行排序。

不幸的是，GridView 控件无法得知数据已排序。正因为如此，当你第一次单击列标题时，它会假设你希望按升序对该列进行排序。如果数据已按该列的该顺序排序，它将只是再次对其进行排序。例如，如果显示产品的 GridView 控件已按名称升序排序，则当用户第一次单击名称列标题时，它将再次按名称升序对产品进行排序。正因为如此，用户会感觉好像什么都没发生。

要解决此问题，可以从 select 方法的 SELECT 语句中删除 ORDER BY 子句。然后，可以添加如图 17-17 所示的代码，以便 GridView 控件执行初始排序。在此，使用 GridView 控件的 Sort 方法在首次加载页面时按名称列升序对产品进行排序。这样一来，GridView 控件便知晓初始排序顺序，当控件首次显示时单击名称标题将按名称降序对产品进行排序。

