

SaveViewState返回的对象由LoadViewState接收，LoadViewState提取数据并将其重新分配给原始对象。

```
protected override void LoadViewState(object savedState)
{
    if (savedState != null)
    {
        var t = (Triplet) savedState;
        base.LoadViewState(t.First);
        DataItem.LoadViewState(t.Second);
        TextStyle.LoadViewState(t.Third);
    }
    else
        base.LoadViewState(null);
}
```

序列化对象上LoadViewState的IStateManager实现决定了每个对象（例如，样式和数据项）如何恢复其自身数据。

请注意，当调用DataItem.LoadViewState时，会调用DataItem的get访问器，并在首次调用时初始化内部_dataItem成员。

## 获取绑定数据

在ASP.NET中，绑定控件通过PerformDataBinding方法获取绑定数据。对于任何数据绑定控件，重写此方法都是强制性的，因为该方法的标准实现不执行任何操作。重要的是要记住，传递给PerformDataBinding的IEnumerable参数表示绑定数据的集合，无论原始绑定数据源的格式如何——无论它是ADO.NET对象、集合还是数据源控件。

以下是GaugeBar控件的PerformDataBinding实现：

```
protected override void PerformDataBinding(IEnumerable data)
{
    // In this control, in spite of the IEnumerable type being used
    // the argument "data" is a single object, not a real list to enumerate.
    // You need to get an enumerator and call MoveNext once to get the effective
    // content to bind.
    if (data == null)
        return;

    var e = data.GetEnumerator();
    e.MoveNext();

    // Set default values for bindable properties
    float displayValue = 0;
    var displayText = String.Empty;

    // Read the value for the Value property
    if (!String.IsNullOrEmpty(DataValueField))
        displayValue = (float) DataBinder.GetPropertyValue(
            e.Current, DataValueField);

    // Read the value for the FormatString property
    if (!String.IsNullOrEmpty(DataTextField))
        displayText = (String) DataBinder.GetPropertyValue(
            e.Current, DataTextField);

    // Fill the DataItem property
    DataItem.Value = displayValue;
    DataItem.Text = displayText;
}
```

在这种情况下，传递给PerformDataBinding的IEnumerable对象只包含一个元素。但是，IEnumerable接口不区分单个元素和元素列表。换句话说，要获取数据对象，您需要获取枚举器并移动到第一个项目：

```
// data is of type IEnumerable
IEnumerator e = data.GetEnumerator();
e.MoveNext();
```

```
// Use e.Current to get the physical data object
```

e.Current表达式返回绑定到控件的数据对象——即您从中提取映射到可绑定属性的字段的容器。如果您知道控件绑定到（例如）DataRow对象，则可以通过以下代码检索Value属性的值：

```
displayValue = ((DataRow) e.Current)[DataValueField];
```

使用DataBinder类可以为您的代码增加更大的灵活性，并使您的代码独立于绑定数据源的类型。DataBinder类上的GetPropertyValue方法使用反射来查询对象，以查看它是否包含指定名称的公共属性：

```
displayText = (string) DataBinder.GetPropertyValue(
    e.Current, DataTextField);
```

GetPropertyValue返回一个对象，并需要强制转换为适当的类型。

剩下的步骤是更新呈现引擎，以便在需要绑定数据时访问DataItem对象。接下来显示的BuildLabel方法显示仪表周围的描述性文本：

```
void BuildLabel(TableCell container)
{
    // Calculate the value to represent
    var valueToRepresent = GetValueToRepresent();

    // Get the string to display on the label
    var msg = GetTextToRepresent();

    var lbl = new Label();
    if (container is TableCell)
        container.Controls.Add(lbl);
    else
        Controls.Add(lbl);

    lbl.Text = String.Format(msg, valueToRepresent, Maximum);
}
```

BuildLabel方法将Label控件添加到正在构建的控件层次结构中。通过标签显示的文本是使用仪表的值和格式字符串组合而成的。Value和FormatString都可以是数据绑定的，也可以是静态分配的。因此，您应该使用一个get函数来检查当前绑定（如果有），并返回绑定值或分配的值。请注意，如果两者都存在，则优先返回绑定值。

```
float GetValueToRepresent()
{
    float f = 0;
    if (DataItem.Value > 0)
        f = DataItem.Value;
    else
        f = Value;

    return f;
}
```

```
string GetTextToRepresent()
{
    var msg = "";
    if (!String.IsNullOrEmpty(DataItem.Text))
        msg = DataItem.Text;
    else
        msg = FormatString;

    return msg;
}
```

无需其他更改即可增强SimpleGaugeBar控件并使其支持数据绑定。

以下代码显示了使用GaugeBar控件并将其绑定到动态生成的DataTable对象的示例页面的Load处理程序：

```
public class MyDataContainer
{
 public float Numbers { get; set; }
 public String Label { get; set; }
}
```

```
protected void Page_Load(object sender, EventArgs e)
{
 // Uses a random number as the value of the GaugeBar.
 // The value is stored in a custom object.
 Random rnd = new Random();
 var container = new MyDataContainer();
 container.Numbers = rnd.Next(0,100);
 container.Label = "{0} out of {1}";
 // Binds the DataTable to the GaugeBar
 GaugeBar1.DataValueField = "Numbers";
 GaugeBar1.DataTextField = "Label";
 GaugeBar1.DataSource = container;
 GaugeBar1.DataBind();
}
```

DataTable有两个列——Numbers和Label，类型分别为float和string。表中包含一个数据行。如果表包含多个行，则根据PerformDataBinding中的代码，只会考虑第一行。

请注意，您也可以使用DataItem属性将数据绑定到GaugeBar控件：

```
GaugeBar1.DataItem.Value = 12;
GaugeBar1.DataItem.Text = "{0} %";
```

请注意，不需要调用DataBind来触发该过程并更新控件的用户界面。

## 构建复合模板控件

CompositeDataBoundControl类是构建丰富、复杂且支持数据绑定的复合控件的起点。复合数据绑定控件必须执行以下操作：

- 作为命名容器。
- 通过CreateChildControls方法创建其自身的用户界面。
- 实现必要的逻辑，以在回发后恢复其子元素层次结构。

好消息是，如果您的控件类派生自CompositeDataBoundControl类，则可以完全忽略第三点。事实上，该类在内部实现了任何必要的逻辑。

### 复合数据绑定控件的一般性

构建复合数据绑定控件时，您主要关心的方面是设计控件的内部层次结构。为此目的需要重写的方法是CreateChildControls的重载版本。此外，您通常会添加样式和模板。

在实际的复合控件中，内部控件树通常非常复杂。最外层容器通常是多行HTML表格（或者可能是一组<div>标签，每个标签都有与之关联的特定语义）。但是，各个单元格和行中的内容可能差异很大，并导致子控件和文本的相当复杂的组合。

### 创建子控件层次结构

您现在应该知道，复合控件通过在CreateChildControls方法的重写中组合控件来构建其自身界面。该方法定义在Control类上，具有以下原型：

```
protected override void CreateChildControls()
```

在CompositeDataBoundControl类中，该方法被重写和重载。特别是，重写版本完成了几个有趣的任务。以下是其伪代码：

```
protected override void CreateChildControls()
{
    Controls.Clear();
    var o = ViewState["_ItemCount"];
    if ((o == null) && RequiresDataBinding)
        EnsureDataBound();
    else
    {
        int numItems = (int) o;
        object[] items = new object[numItems];
        CreateChildControls(items, false);
        base.ClearChildViewState();
    }
}

