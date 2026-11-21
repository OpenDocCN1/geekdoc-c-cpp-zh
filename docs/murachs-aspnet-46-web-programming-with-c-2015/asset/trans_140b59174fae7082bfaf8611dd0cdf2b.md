

## 如何将数据访问类与模型绑定一起使用

如前所述，当你使用 Visual Studio 为使用模型绑定的数据控件的方法生成起始代码时，代码存储在页面的代码隐藏文件中。然而，如你在第 17 章中所学，将数据访问代码放在单独的类中被视为最佳实践。图 18-18 向你展示了在使用模型绑定时如何执行此操作。

本图顶部的 aspx 代码显示了一个使用带有模型绑定的数据访问类的 GridView 控件。要使其正常工作，该控件包含其 CallingDataMethods 事件的事件处理程序。虽然此处未显示，但你应该知道，可以使用 IntelliSense 生成此方法，使用与本章前面看到的生成其他方法相同的技术。

在 CallingDataMethods 事件处理程序中，你创建数据访问类的新实例，并将其分配给传递给事件处理程序的 CallingDataMethodsEventArgs 对象的 DataMethodsObject 属性。这样，绑定控件就知道哪个类包含它需要的方法。例如，在此处显示的事件处理程序中，会创建 CategoryDB 类的新实例并将其分配给 DataMethodsObject 属性。

本图中的最后一个示例显示了 CategoryDB 类的代码。请注意，此类包含一个类变量，用于存储对象上下文的实例。然后，它包含一个构造函数，用于创建该对象并将其存储在变量中。当 CallingDataMethods 事件处理程序创建 CategoryDB 类的实例时，将执行此构造函数。

此处显示的 select 和 update 方法的代码与你之前见过的方法类似。事实上，select 方法与你在代码隐藏文件中找到的方法相同。但是，update 方法将 ModelMethodContext 对象作为其第二个参数。此对象从绑定控件传递到 update 方法，并提供对页面的 ModelState 属性和 TryUpdateModel 方法的访问。这很合理，因为 update 方法不再位于页面的代码隐藏文件中。

顺便说一句，你应该知道，ModelMethodContext 对象也会传递给数据访问类的 select、insert 和 delete 方法。但是，如果某个方法不需要它，你可以从方法签名中省略它，如本示例中的 select 方法所示。

在该数据访问类中，你还应该注意的最后一点是，select 和 update 方法的名称与你在代码隐藏文件中生成方法存根时使用的名称不同。虽然你仍然可以生成方法存根，然后将方法剪切并粘贴到数据访问类中，但通常在这样做时会更改方法名称，使其与你在其他数据访问类中找到的名称相似。如果这样做，请不要忘记将绑定控件的方法属性值更改为新名称。

### 使用单独数据访问类的 GridView 的 aspx 代码

```
<asp:GridView ID="grdCategories" runat="server"
    AutoGenerateColumns="false" DataKeyNames="CategoryID"
    ItemType="Ch18CategoryMaintenance.Models.Category"
    OnCallingDataMethods="grdCategories_CallingDataMethods"
    SelectMethod="GetCategories" UpdateMethod="UpdateCategory">
    <Columns>...</Columns>
</asp:GridView>
```

### 标识数据访问类的事件处理程序

```
protected void grdCategories_CallingDataMethods(object sender,
    CallingDataMethodsEventArgs e)
{
    e.DataMethodsObject = new Ch18CategoryMaintenance.Models.CategoryDB();
}
```

### Models 文件夹中的 CategoryDB 数据访问类

```
public class CategoryDB
{
    HalloweenEntities db;
    public CategoryDB() {
        db = new HalloweenEntities();
    }

    public IQueryable<Category> GetCategories() {
        return from c in db.Categories orderby c.LongName select c;
    }

    public void UpdateCategory(string CategoryID, ModelMethodContext cxt)
    {
        Category item = /* query to retrieve the category goes here */
        if (item == null) {
            cxt.ModelState.AddModelError("", "Category not found");
            return;
        }

        cxt.TryUpdateModel(item);
        if (cxt.ModelState.IsValid) {
            /* code to update the database goes here */
        }
    }
}
```

### 描述

- 与模型绑定一起使用的数据访问类需要对象上下文的实例，以及所需的 select、update、insert 和 delete 方法。在上述代码中，对象上下文在构造函数中实例化。
- 要使用数据访问类，必须为绑定控件的 CallingDataMethods 事件包含一个事件处理程序。该事件处理程序应创建数据访问类的实例，并将其分配给传递给事件处理程序的 CallingDataMethodsEventArgs 对象的 DataMethodsObject 属性。
- 可以使用传递给这些方法的 ModelMethodContext 对象在任何数据访问方法中访问 ModelState 属性和 TryUpdateModel 方法。

## 产品维护应用程序

为了让你更好地了解如何使用模型绑定来更新、删除和插入数据，以下主题介绍了一个维护 Halloween 数据库中 Products 表的应用程序。此应用程序的工作方式与你在第 15 章中看到的产品维护应用程序类似。

### 应用程序的操作

图 18-19 显示了产品维护应用程序的操作。此应用程序使用 GridView 控件列出页面左侧的产品。该控件使用分页，以便用户可以浏览整个 Products 表。它还使用排序，以便用户可以按 ID 或名称对产品进行排序。

当用户单击产品的 Select 按钮时，该产品的详细信息将显示在页面右侧的 DetailsView 控件中。然后，用户可以编辑或删除所选产品。用户还可以插入新产品。

### 用于绑定的方法

图 18-19 还介绍了用于绑定的方法的签名。这些方法存储在名为 ProductDB 的数据访问类中。第一个 select 方法用于获取在 GridView 控件中显示的产品。第二个 select 方法用于获取在 GridView 控件中选中并在 DetailsView 控件中显示的产品。第三个 select 方法用于获取在用户更新或插入产品时在 DetailsView 控件中显示的下拉列表中显示的类别。最后，update 和 delete 方法用于更新和删除在 DetailsView 控件中显示的产品，insert 方法用于使用 DetailsView 控件插入新产品。

请注意，与你在第 17 章中看到的数据访问类中的方法不同，这些方法不是静态的。这样，可以创建数据访问类的实例并将其传递给 GridView 和 DetailsView 控件。还要注意，update、insert 和 delete 方法包含 ModelMethodContext 对象的参数，如前一图中所述。

### 产品维护应用程序

![](img/5cb033197cf93d63092d2de16fc45438_698_0.png)

### ProductDB 类的方法

| 类型 | 签名 |
| :--- | :--- |
| 查询 | `public IQueryable<Product> GetProducts()`<br>`public Product GetProduct([Control] string grdProducts)`<br>`public IQueryable<Category> GetCategories()` |
| 更新 | `public void UpdateProduct(string ProductID, ModelMethodContext cxt)` |
| 删除 | `public void DeleteProduct(string ProductID, ModelMethodContext cxt)` |
| 插入 | `public void InsertProduct(ModelMethodContext cxt)` |

### 描述

- 此版本的产品维护应用程序使用 GridView 控件显示产品列表。当用户在此控件中选择产品时，其详细信息将显示在 DetailsView 控件中。然后，用户可以使用此控件更新或删除产品，或添加新产品。
- GridView 和 DetailsView 控件使用模型绑定来访问 Halloween 数据库的 Products 和 Categories 表。
- 名为 ProductDB 的数据访问类提供模型绑定所需的 select、insert、update 和 delete 方法。

