

> 注意 辅助方法还提供强类型变体来访问模型成员，如“强类型辅助方法”部分所示。

## 定义 HTML 属性

大多数 HTML 辅助方法都有重载，可用于传递任何 HTML 属性。例如，以下 `TextBox` 方法创建类型为 `text` 的 `input` 元素。第一个参数定义名称；第二个参数定义与文本框一起设置的值。`TextBox` 方法的第三个参数为 `object` 类型，可用于传递匿名类型，其中每个属性都更改为 HTML 元素的属性。在此，输入类型 `maxlength` 属性的值设置为 15，class 属性设置为 `CSSDemo`。因为 class 是 C# 关键字，无法将其设置为属性。相反，它以 `@` 作为前缀以生成用于 CSS 样式的 class 属性：

```
@Html.TextBox("text1", "input text here",
new { required = true, maxlength: 15, @class="CSSDemo" });
```

此处显示生成的 HTML 输出：

```
<input class="text" id="text1" maxlength="15" name="text1" required="required"
type="text" value="input text here" />
```

## 创建列表

用于显示列表，存在 `DropDownList` 和 `ListBox` 等辅助方法。这些方法创建 HTML `select` 元素。

在控制器中，首先创建一个包含键和值的字典。然后使用自定义扩展方法 `ToSelectListItems` 将字典转换为 `SelectListItem` 列表。`DropDownList` 和 `ListBox` 方法使用 `SelectListItem` 集合（代码文件 `MVCSampleApp/Controllers/HelpersMethodsController.cs`）：

```
public ActionResult HelperList()
{
var cars = new Dictionary<int, string>();
cars.Add(1, "Red Bull Racing");
cars.Add(2, "McLaren");
cars.Add(3, "Lotus");
cars.Add(4, "Ferrari");
return View(cars.ToSelectListItems(4));
}
```

自定义扩展方法 `ToSelectListItems` 定义在扩展 `IDictionary<int, string>`（即 `cars` 集合的类型）的类 `SelectListItemsExtensions` 中。在实现中，字典中的每个项都返回一个新的 `SelectListItem` 对象：

```
public static class SelectListItemsExtensions
{
public static IEnumerable<SelectListItem> ToSelectListItems(
this IDictionary<int, string> dict, int selectedId)
{
return dict.Select(item =>
new SelectListItem
{
Selected = item.Key == selectedId,
Text = item.Value,
Value = item.Key.ToString()
});
}
}
```

在视图中，辅助方法 DropDownList 直接访问从控制器返回的 Model（代码文件 `MvcSampleApp/Views/HelperMethods/HelperList.cshtml`）：

```
@{
    ViewBag.Title = "Helper List";
}

@model IEnumerable<SelectListItem>

<h2>Helper</h2>
@Html.DropDownList("carslist", Model)
```

生成的 HTML 创建一个带有 option 子元素的 select 元素，这些子元素从 SelectListItem 创建，并定义从控制器返回的选定项：

```
<select id="carslist" name="carslist">
    <option value="1">Red Bull Racing</option>
    <option value="2">McLaren</option>
    <option value="3">Mercedes</option>
    <option selected="selected" value="4">Ferrari</option>
</select>
```

## 强类型辅助方法

HTML 辅助方法提供强类型方法来访问从控制器传递的模型。这些方法都以 For 结尾。例如，不使用 TextBox 方法，此处可以使用 TextBoxFor 方法。

下一个示例再次使用返回单个条目的控制器（代码文件 `MvcSampleApp/Controllers/HelperMethodsController.cs`）：

```
public ActionResult StronglyTypedMenu()
{
    var menu = new Menu
    {
        Id = 1,
        Text = "Schweinsbraten mit Knödel und Sauerkraut",
        Price = 6.9,
        Date = new DateTime(2012, 10, 5),
        Category = "Main"
    };
    return View(menu);
}
```

视图使用 Menu 类型作为模型，因此可以使用 DisplayNameFor 和 DisplayFor 方法以强类型方式访问属性。DisplayNameFor 默认返回属性的名称（此处为 Text 属性），而 DisplayFor 返回属性的值（代码文件 `MvcSampleApp/Views/HelperMethods/StronglyTypedMenu.cshtml`）：

```
@Html.DisplayNameFor(m => m.Text)
<br />
@Html.DisplayFor(m => m.Text)
```

同样，可以使用 Html.TextBoxFor (m => m.Text)，它返回一个 input 元素，用于设置模型的 Text 属性。此方法还使用添加到 Menu 类型 Text 属性的特性。Text 属性添加了 Required 和 MaxStringLength 特性，这就是为什么 TextBoxFor 方法返回 data-val-length、data-val-length-max 和 data-val-required 属性：

```
<input data-val="true"
    data-val-length="The field Text must be a string with a maximum length of 50."
    data-val-length-max="50" data-val-required="The Text field is required."
    id="Text" name="Text" type="text"
    value="Schweinsbraten mit Knödel und Sauerkraut" />
```

## 编辑器扩展

不必为每个属性使用至少一个辅助方法，EditorExtensions 类的辅助方法可为类型的所有属性提供编辑器。

使用与之前相同的 Menu 模型，使用 Html.EditorFor(m => m) 方法构建编辑菜单的完整 UI。此方法调用的结果如图 41-10 所示。

不使用 Html.EditorFor(m => m)，可以使用 Html.EditorForModel()。EditorForModel 方法仅使用视图的模型，无需显式指定。EditorFor 在使用其他数据源（例如，仅模型提供的属性）方面更具灵活性，而 EditorForModel 需要添加的参数更少。

![](img/9fdff676649c44eb6299d9627f96c2c3_1366_0.png)

## 创建自定义辅助方法

Razor 具有创建自定义辅助方法的特定语法。创建辅助方法的一种方式是创建扩展 HtmlHelper 或 HtmlHelper<TModel> 类型的扩展方法。这样，辅助方法可以像所有其他 HTML 辅助方法一样使用，使用返回 HtmlHelper 的 html 属性。

创建辅助方法的另一种方式是使用 Razor helper 关键字。这会创建一个可在 Razor 视图中实现和使用的方法。以下代码片段中显示的辅助方法 DisplayDate 接收带参数的 DateTime，如果传递的日期早于今天，则写入 span 元素。在辅助方法实现中，混合 HTML 和代码的方式与在 Razor 中习惯的方式相同。然后该方法直接从视图中使用。

```
@helper DisplayDate(DateTime day)
{
    if (day < DateTime.Today)
    {
        <span>History day</span>
    }
    @String.Format("{0:d}", day);
}
@Html.DisplayFor(m => m.Text)
@Html.DisplayFor(m => m.Price)
@Html.TextBoxFor(m => m.Text)
@DisplayDate(Model.Date)
```

## 模板

扩展 HTML 辅助方法结果的绝佳方式是使用模板。模板是 HTML 辅助方法隐式或显式使用的简单视图。模板存储在特殊文件夹中。显示模板存储在视图文件夹中的 DisplayTemplates 文件夹内（例如，Views/HelperMethods），或在共享文件夹（Shared/DisplayTemplates）中。共享文件夹由所有视图使用；特定视图文件夹仅由该文件夹内的视图使用。对于编辑器模板，使用 EditorTemplates 文件夹。

现在来看一个示例（代码文件 `MVCsampleApp/Models/Menu.cs`）。使用 Menu 类型时，Date 属性带有值为 DataType.Date 的 DataType 特性。指定此特性后，DateTime 类型不显示为日期和时间，而仅显示短日期格式：

```
public class Menu
{
    public int Id { get; set; }
    [Required, StringLength(50)]
    [DisplayFormat(NullDisplayText = "(no text)")]
    public string Text { get; set; }
    [DataType(DataType.Date)] public DateTime Date { get; set; }
    [StringLength(10)] public string Category { get; set; }
}

