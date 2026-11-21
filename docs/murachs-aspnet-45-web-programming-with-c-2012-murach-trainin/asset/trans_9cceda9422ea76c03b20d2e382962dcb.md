

## CategoryDB.cs 文件

```
[DataObjectMethod(DataObjectMethodType.Delete)]
public static int DeleteCategory(Category category)
{
    int deleteCount = 0;
    string del = "DELETE FROM Categories "
    + "WHERE CategoryID = @CategoryID "
    + "AND ShortName = @ShortName "
    + "AND LongName = @LongName";
    using (SqlConnection con = new SqlConnection(GetConnectionString())) {
    using (SqlCommand cmd = new SqlCommand(del, con)) {
    cmd.Parameters.AddWithValue("@CategoryID", category.CategoryID);
    cmd.Parameters.AddWithValue("@ShortName", category.ShortName);
    cmd.Parameters.AddWithValue("@LongName", category.LongName);
    con.Open();
    deleteCount = cmd.ExecuteNonQuery();
    }
    }
    return deleteCount;
}
```

```
[DataObjectMethod(DataObjectMethodType.Update)]
public static int UpdateCategory(Category original_Category,
Category category)
{
    int updateCount = 0;
    string up = "UPDATE Categories "
    + "SET ShortName = @ShortName, "
    + "LongName = @LongName "
    + "WHERE CategoryID = @Original_CategoryID "
    + "AND ShortName = @Original_ShortName "
    + "AND LongName = @Original_LongName";
    using (SqlConnection con = new SqlConnection(GetConnectionString())) {
    using (SqlCommand cmd = new SqlCommand(up, con)) {
    cmd.Parameters.AddWithValue("@ShortName", category.ShortName);
    cmd.Parameters.AddWithValue("@LongName", category.LongName);
    cmd.Parameters.AddWithValue("@Original_CategoryID",
    original_Category.CategoryID);
    cmd.Parameters.AddWithValue("@Original_ShortName",
    original_Category.ShortName);
    cmd.Parameters.AddWithValue("@Original_LongName",
    original_Category.LongName);
    con.Open();
    updateCount = cmd.ExecuteNonQuery();
    }
    con.Close();
    return updateCount;
    }
}
```

## 如何将分页和排序与对象数据源一起使用

当您使用对象数据源时，应当知道它不会自动为 GridView 控件等控件提供分页或排序功能。因此，您需要设置对象数据源中用于分页和排序的属性，并且需要在数据访问类中实现分页和排序。如果选择方法最初返回的数据已排序，您还需要在代码隐藏文件中对此进行处理。

## 如何配置用于分页和排序的 ObjectDataSource 控件

要创建提供分页功能的 ObjectDataSource 控件，需设置图 17-17 中显示的前四个属性。当设置为 True 时，EnablePaging 属性为控件启用分页。然后，StartRowIndexParameterName 和 MaximumRowsParameterName 属性指定数据访问类中选择方法将用于确定方法返回哪些行的参数名称。您将在图 17-19 中看到其工作示例。目前，只需意识到：当使用分页控件在绑定控件中显示另一页数据时，绑定控件会将要分配给这两个参数的值传递给 ObjectDataSource 控件。

第四个属性 SelectCountMethod，命名数据访问类中返回选择方法检索的总行数的方法。绑定到对象数据源的控件使用此值来确定显示哪些分页控件。例如，如果绑定控件使用首页、上一页、下一页和末尾分页控件，它将能够确定何时显示第一页或最后一页，从而可以省略首页和上一页或下一页和末尾分页控件。此图顶部显示的 GridView 控件对此进行了说明。在此示例中，显示的是第一页，因此未包含首页和上一页分页控件。

此图中的最后一个属性 SortParameterName，提供选择方法中将用于对数据进行排序的参数名称。当用户单击提供排序功能的绑定控件中某个列的列标题时，该控件会将排序序列传递给对象数据源。例如，如果用户单击此处所示 GridView 控件中的 ID 标题，则排序序列 "ProductID" 会被传递给对象数据源。如果用户再次单击此列标题，则排序序列 "ProductID DESC" 会被传递给对象数据源。随后，对象数据源将排序序列传递给选择方法。

顺便说一句，如果您使用向导从提供分页或排序功能的数据访问类创建 ObjectDataSource 控件，应当知道向导会要求您定义选择方法使用的参数。但是，由于这些参数由控件的属性标识，因此在显示“定义参数”步骤时，您可以直接单击“完成”。随后，您需要删除默认生成的参数。

## 提供分页和排序功能的 GridView 控件

| ID | 名称 | 类别 | 单价 | 库存 |
|---|---|---|---|---|
| pow01 | Austin Powers | 服装 | $79.99 | 25 |
| bdl01 | Black Light | 特效 | $19.99 | 200 |
| vader01 | Darth Vader Mask | 面具 | $19.99 | 100 |
| cat01 | Deranged Cat | 道具 | $19.99 | 45 |
| bats01 | Flying Bats | 道具 | $69.99 | 25 |
| fog01 | Fog Juice (1qt) | 特效 | $9.99 | 500 |
| fog01 | Fog Machine | 特效 | $34.99 | 100 |
| frank01 | Frankenstein | 服装 | $39.99 | 100 |

## 用于分页和排序的 ObjectDataSource 控件的属性

| 属性 | 说明 |
|---|---|
| EnablePaging | 指示 ObjectDataSource 控件是否支持分页。值为 True 时表示支持。 |
| StartRowIndexParameterName | 选择方法中接收要检索的第一行索引的参数名称。 |
| MaximumRowsParameterName | 选择方法类中接收要检索的最大行数的参数名称。 |
| SelectCountMethod | 返回选择方法检索的总行数的公共方法名称。 |
| SortParameterName | 数据访问类中选择方法用于对数据进行排序的参数名称。 |

## 如何为控件配置分页

- 要将分页与绑定到对象数据源的 GridView 等控件一起使用，需设置上述 ObjectDataSource 控件的前四个属性。
- 当单击绑定控件上的分页控件时，要显示的起始行索引和要显示的最大行数会被传递给 ObjectDataSource 控件。随后，ObjectDataSource 控件将这些值传递给控件的 StartRowIndexParameterName 和 MaximumRowsParameterName 属性所指定的选择方法的参数。
- 除了检索要显示的行的选择方法之外，数据访问类还必须包含一个返回检索的总行数的方法。该方法在 ObjectDataSource 控件的 SelectCountMethod 属性中命名，并由绑定控件用于确定显示哪些分页控件。

## 如何为控件配置排序

- 要将排序与绑定到对象数据源的控件一起使用，必须设置 ObjectDataSource 控件的 SortParameterName 属性。
- 当单击绑定控件中提供排序功能的某个列的列标题时，该列的 SortExpression 属性值会被传递给 ObjectDataSource 控件，随后由它传递给 SortParameterName 属性所指定的选择方法的参数。

## 提供分页和排序功能的 aspx 文件

图 17-18 展示了您在上一图中看到的 GridView 控件及其绑定的 ObjectDataSource 控件的 aspx 代码。在此，您可以看到 GridView 控件的 AllowPaging 和 AllowSorting 属性均设置为 True。此外，OnSorting 属性指示当用户单击提供排序功能的列标题时，将执行 grdProducts_Sorting 事件处理程序。您将在片刻后了解此举的必要性。

此 GridView 控件还为其产品 ID、名称和类别 ID 列包含 SortExpression 属性。请注意，类别 ID 列的排序表达式包括两个列的名称。这样，此应用程序的工作方式将与第 14 章的产品列表应用程序相同。

为了使 ObjectDataSource 控件提供分页功能，其 EnablePaging 属性设置为 True。此外，其 StartRowIndexParameterName、MaximumRowsParameterName 和 SelectCountMethod 属性设置为适当的值。为了提供排序功能，其 SortParameterName 属性也已设置。

## 提供排序功能的代码隐藏文件

在许多情况下，与对象数据源关联的选择方法将按排序序列返回数据。例如，图 17-18 中 ObjectDataSource 控件所使用的 ProductDB 类的 GetProducts 方法检索的数据按名称升序排序，如图 17-17 中的 GridView 控件所示。然后，如果用户单击此列的列标题，数据应按此列降序排序。

不幸的是，GridView 控件无法得知数据的排序方式。因此，第一次单击列标题时，它会假设您希望按升序对列进行排序。为了在首次单击列标题时即可按降序对列进行排序，您可以将类似图 17-18 中所示的代码添加到代码隐藏文件中。

首先，首次加载页面时，Page_Load 事件处理程序会向视图状态添加一个名为 InitialSort 的项并将其值设置为 True。这表示数据按其初始序列排序。换句话说，数据按选择方法指定的序列排序。

每次用户单击列标题对数据进行排序时，都会执行 grdProducts_Sorting 事件处理程序。该事件处理程序首先检查 InitialSort 项是否存在（首次单击列标题时会存在）。随后，它从视图状态中移除该项，并检查 e 参数的 SortExpression 属性是否等于 ProductDB 类中声明的默认排序列。如果相等，则表示用户单击了最初用于对数据进行排序的列的列标题。随后，将 e 参数的 SortDirection 属性设置为指示列应按降序排序。请注意，此后每次用户单击列标题时，视图状态项均为 null，该事件处理程序不会执行任何处理。

