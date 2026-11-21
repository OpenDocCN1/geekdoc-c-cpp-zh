

## 如何完成用于更新、插入和删除数据的方法

图 18-16 展示了如何修改上一图中看到的生成代码，以完成更新、插入和删除方法。请注意，这些方法假设存在一个名为 db 的类变量，它引用对象上下文的实例。它还假设已为应用程序的 Models 命名空间添加了 using 指令。

此处所示的更新方法接受一个名为 CategoryID 的字符串参数。如所要求，该参数与 DetailsView 控件的 DataKeyNames 属性所指定的键字段具有相同的名称和数据类型。更新方法使用 CategoryID 值从对象上下文中检索要更新的 Category 对象。

遵循生成代码推荐的模式，更新方法随后检查类别是否存在于数据库中。如果不存在，该方法向页面的 ModelStateDictionary 对象添加一条消息，然后将控制权返回给 DetailsView 控件。否则，它调用 TryUpdateModel 方法，使用 DetailsView 控件中的值更新 Category 对象。之后，它检查 TryUpdateModel 方法是否生成了任何错误。如果没有，它调用对象上下文的 SaveChanges 方法将更新后的对象保存到数据库。然后，它再次绑定 GridView 控件，以便显示更新后的值。

插入方法首先创建一个新的 Category 对象。然后，它将 Category 对象传递给 TryUpdateModel 方法，该方法从 DetailsView 控件中获取对象的值。

接下来，插入方法检查 TryUpdateModel 方法是否生成了任何错误。如果没有，它将新的 Category 对象添加到对象上下文的 Categories 集合中，然后调用 SaveChanges 方法将新类别插入数据库。最后，它绑定 GridView 控件，以便显示新的 Category。

删除方法接受一个名为 CategoryID 的字符串，它与 DetailsView 控件的 DataKeyNames 属性所指定的键字段的名称和数据类型匹配。然后，它使用 CategoryID 值从对象上下文中检索要删除的 Category 对象。如果找到该类别，它调用 Categories 集合的 Remove 方法将对象标记为删除。最后，它调用 SaveChanges 方法从数据库中删除该类别，并绑定 GridView 控件，以便不再显示该类别。

## 更新 Category 对象的方法

```csharp
public void dvCategory_UpdateItem(string CategoryID)
{
    var item = (from c in db.Categories
                where c.CategoryID == CategoryID
                select c).FirstOrDefault();
    if (item == null) {
        ModelState.AddModelError("",
            $"Item with id {CategoryID} was not found");
        return;
    }
    TryUpdateModel(item);
    if (ModelState.IsValid) {
        db.SaveChanges();
        grdCategories.DataBind();
    }
}
```

## 插入新 Category 对象的方法

```csharp
public void dvCategory_InsertItem()
{
    var item = new Category();
    TryUpdateModel(item);
    if (ModelState.IsValid) {
        db.Categories.Add(item);
        db.SaveChanges();
        grdCategories.DataBind();
    }
}
```

## 删除 Category 对象的方法

```csharp
public void dvCategory_DeleteItem(string CategoryID)
{
    var item = (from c in db.Categories
                where c.CategoryID == CategoryID
                select c).FirstOrDefault();
    if (item != null) {
        db.Categories.Remove(item);
        db.SaveChanges();
        grdCategories.DataBind();
    }
}
```

## 说明

- 更新和删除方法的参数必须与绑定控件上设置为 DataKeyNames 值的字段具有相同的名称和数据类型。
- 如果未找到具有给定值的实体对象，更新方法会向 ModelStateDictionary 对象添加一个错误，然后结束该方法。否则，将使用 DetailsView 控件中的值更新实体和数据库。
- 插入方法创建一个新的实体对象，将 DetailsView 控件中的值分配给该实体，将实体添加到模型中，然后将其保存到数据库。
- 删除方法检索要删除的实体对象，如果存在，则将其标记为删除并将其从数据库中移除。

## 如何处理并发和数据验证异常

如您所知，使用 EF 时，可以通过将对象上下文的 SaveChanges 方法编写在 try-catch 语句的 try 块中，并在发生异常时从数据库重新加载新值来处理并发异常。使用模型绑定时，也可以将并发错误添加到 ModelStateDictionary 对象。然后，可以在验证摘要控件中显示这些错误。可以使用类似的技术来捕获和显示使用模型绑定时可能发生的数据验证异常。这些异常包括尝试将 null 值保存到不允许 null 的字段，或尝试保存具有错误数据类型的值。

图 18-17 显示了一个同时捕获并发异常和数据验证异常的 try-catch 语句。要捕获并发异常，请使用 System.Data.Entity.Infrastructure 命名空间中的 DbUpdateConcurrencyException 类。要捕获数据验证异常，请使用 System.Data.Entity.Validation 命名空间中的 DbEntityValidationException 类。如果发生这些异常之一，它将被传递给处理异常的方法。

处理并发异常的方法只是从数据库重新加载数据，然后向 ModelStateDictionary 对象添加一个错误。处理数据验证异常的方法稍微复杂一些，因为可能会发生多个验证异常。首先，使用 foreach 语句遍历异常对象的 EntityValidationErrors 集合。此集合中的每个对象包含单个实体的验证结果。然后，在此循环中，使用另一个 foreach 循环获取该实体的验证异常。对于每个异常，将包含异常 ErrorMessage 属性的错误添加到 ModelStateDictionary。

向 ModelStateDictionary 对象添加错误时，可以在验证摘要控件中显示它们，如本图顶部所示。为此，只需将控件的 ShowModelStateErrors 属性设置为 true 即可。

## 显示数据验证错误的验证摘要控件

![](img/5cb033197cf93d63092d2de16fc45438_694_0.png)

## 处理并发和验证错误的 try-catch 语句

```csharp
try { db.SaveChanges(); }
catch (DbUpdateConcurrencyException ex) { HandleConcurrencyError(ex); }
catch (DbEntityValidationException ex) { HandleValidationError(ex); }
```

## 处理并发错误的方法

```csharp
private void HandleConcurrencyError(DbUpdateConcurrencyException ex)
{
    ex.Entries.Single().Reload();
    ModelState.AddModelError("",
        "Another user changed or deleted that category.");
}
```

## 处理验证错误的方法

```csharp
private void HandleValidationError(DbEntityValidationException ex)
{
    foreach (var ve in ex.EntityValidationErrors) {
        foreach (var e in ve.ValidationErrors) {
            ModelState.AddModelError("", $"Error: {e.ErrorMessage}");
        }
    }
}
```

## 说明

- 发生并发错误时，会引发 DbUpdateConcurrencyException。此异常位于 System.Data.Entity.Infrastructure 命名空间中。
- 发生验证错误时，会引发 DbEntityValidationException。此异常位于 System.Data.Entity.Validation 命名空间中。
- 可以遍历 DbEntityValidationException 的 EntityValidationErrors 集合，然后遍历每个 EntityValidationErrors 对象的 ValidationErrors 集合，以检索特定的验证错误。
- 要在验证摘要控件中显示 ModelStateDictionary 对象中的错误，请将控件的 ShowModelStateErrors 属性设置为 True。

