
The BarChartItemCreated event is fired whenever a new table row is added to represent a bar. The BarChartItemDataBound event fires when a newly added table row is bound to its data. The former event fires regardless of the working mode of the control. The latter fires only when the control is created in binding mode.

The data carried out with the event is grouped in the BarChartItemEventArgs class:

```
public class BarChartItemEventArgs : EventArgs
{
    private BarChartItem _item;
    public BarChartItemEventArgs(BarChartItem item)
    {
        _item = item;
    }

    // Properties
    public BarChartItem Item
    {
        get { return _item; }
    }
}
```

Both events are fired from within the CreateBarChartItem method:

```
BarChartItem CreateBarChartItem(Table t, BarChartItemType itemType,
    object dataItem, bool useDataSource)
{
    // Create a new row for the outermost table
    var item = new BarChartItem(itemType);

    // Create cells for the label and value
    var labelCell = CreateLabelCell(item);
    var valueCell = CreateValueCell(item);

    var argsCreated = new BarChartItemEventArgs(item);
    OnBarChartItemCreated(argsCreated);

    ...

    if (useDataSource)
    {
        ...

        BarChartItemEventArgs argsData = new BarChartItemEventArgs(item);
        OnBarChartItemDataBound(argsData);
    }
}
```

## Using the BarChart Control

Let’s see how to consume these events from within a host page. The following markup enables a BarChart control in an ASP.NET page:

```
<x:BarChart runat="server" id="BarChart1"
Maximum="100" SubTitle="Subtitle" Title="Title"
OnBarChartDataBound="BarChart1_BarChartDataBound" >
...
</x:BarChart>
```

Nothing in the preceding markup indicates the data source. In the Page_Load event, the control is bound to its data—a collection of custom objects with a couple of properties. One property indicates the amount of sales for an employee in the specified year; the other indicates the name of the employee:

```
protected void Button1_Click(object sender, EventArgs e)
{
var data = GetDataByYear(1997);
BarChart1.Maximum = 150000;
BarChart1.Title = "Northwind Sales";
BarChart1.SubTitle = "(Year 1997)";
BarChart1.DataSourceField = "Employee";
BarChart1.DataValueField = "Sales";
BarChart1.DataBind();
}
```

The bar chart shown in Figure 12-3 is obtained by running the preceding code. The sample page handles the BarChartDataBound event through the following code:

```
void BarChart1_BarChartDataBound(object sender, BarChartItemEventArgs e)
{
// Get the amount of sales for the current bar
var sales = (Decimal) DataBinder.GetPropertyValue(
e.Item.DataItem, "sales");

// Add a ToolTip
var tip = sales.ToString();
e.Item.Attributes["title"] = tip;

// Highlight bar where sales > 50000
if (sales > 50000)
e.Item.Cells[1].BackColor = Color.LightGreen;
}
```

The amount of sales for the current employee is retrieved and added to the row as a ToolTip. In addition, if the sales are larger than 50,000, the cell is highlighted by using a different background color. (See Figure 12-5)

![](img/d5885b58b7e505fdf2c39c12f41dce6f_578_0.png)

FIGURE 12-5 Output of a BarChart control modified by page-level event handlers.

> Note All data-bound controls feature a couple of common events: DataBinding and DataBound. The former event fires before the data-binding process begins. The DataBound event, on the other hand, signals that the data-binding phase has terminated.

## Adding Template Support

The BarChart control accepts two strings to display as the title and subtitle of the chart. Likewise, you can define a similar property for the footer. Title, subtitle, and footer are distinct items in the BarChart control hierarchy. What are you allowed to display in these items? As long as the properties are implemented as plain strings, there’s not much more than static text that can show up through the items.

A bit more flexibility can be added with format strings. A format string is a string that contains a predefined number of placeholders that the control machinery fills with internal data. For example, the FormatString property of the GaugeBar defaults to {0} / {1}—namely, a format string with two placeholders. The string is resolved as follows:

```
// First placeholder gets the Value to represent
// Second placeholder gets the Maximum value that can be represented
String.Format(FormatString, Value, Maximum);
```

You can enrich the format string with HTML tags to obtain more appealing results but, in the long run, this approach results in unmanageable code. A much better route to deep customizations of the user interface of controls is to use templates.

## Templates and User Controls

In ASP.NET, you can import templates in two ways: through properties of type ITemplate or by dynamically loading user controls. A Web user control is a custom component that can be used wherever a server control is valid. You can import such a user-defined control into the layout of the main control and make the interface more flexible and generic. You put a PlaceHolder control in the location in which you want custom contents to be injected, and then at run time you create an instance of the user control and add it to the Controls collection of the placeholder:

```
placeHolder.Controls.Add(Page.LoadControl("usercontrol1.ascx"));
```

The right time to call this code is early in the control life cycle—that is, in an Init event handler. Using the LoadControl method, the code of the template is insulated in a separate file. This can be a good thing or a bad thing, depending on the context. If the template you want to implement is complex, keeping it off the main page is positive. Otherwise, it would certainly add a layer of unnecessary complexity. Having the template directly available in the source code of the page authoring the page much more intuitive and fast because you don't have to follow code into a separate file.

There's also a sort of compromise between the two approaches. You can define an ITemplate property in the control and leave the page author free to decide how to set it—with statically defined markup or using the contents of an .ascx file.

## Defining a Template Property

A template property represents a collection of text and controls that is hosted within a container. The container is also responsible for exposing properties that page authors can use to create data-bound expressions. The following code snippet shows how to define a template property named TitleTemplate:

```
[PersistenceMode(PersistenceMode.InnerProperty)]
[TemplateContainer(typeof(TemplateContainer))]
public ITemplate TitleTemplate
{
    get { return _titleTemplate; }
    set { _titleTemplate = value; }
}
```

The storage of the template is guaranteed by the private member _titleTemplate, defined as follows:

```
private ITemplate _titleTemplate = null;
```

A template property is characterized by a couple of attributes: PersistenceMode and TemplateContainer.

The PersistenceMode attribute indicates how a control property is persisted declaratively in a page host. Table 12-5 lists possible modes of persistence.

## TABLE 12-5 Persistence Modes for Control Properties

| Property | Description |
| :--- | :--- |
| Attribute | The property persists as an encoded HTML attribute in the final markup. |
| EncodedInnerDefaultProperty | The property persists as the only inner text of the control. The property value is HTML encoded. Only a string can be given this designation. |
| InnerDefaultProperty | The property persists in the control as inner text and is the element's default property. Only one property can be designated the default property. |
| InnerProperty | The property persists in the control as a nested tag. This is commonly used for complex objects with templates and styles. |

The most common setting is InnerProperty, which instructs Microsoft Visual Studio to save the contents of the template as a nested tag named after the property:

```
<x:BarChart runat="server" ID="BarChart1" ... >
<TitleTemplate>
...
</TitleTemplate>
</x:BarChart>
```

If you choose InnerDefaultProperty, you can have only one nested tag; by opting for InnerProperty, you can have as many nested tags as needed. This is good for rich controls with multiple templates and styles.

The TemplateContainer attribute declares the type of the naming container that will contain the template once it is created. As mentioned, a template is hosted by a container which, in turn, is appended to the control's Controls collection. The TemplateContainer attribute references a type that you, as a control developer, are responsible for declaring.

## Defining a Template Container

A template container type is a simple Web control decorated with the INamingContainer interface. This control can be given any public members you like. However, it will typically expose the host control as a whole and a bunch of quick-access properties. Here's a sample container type for the TitleTemplate property:

```
public class TitleTemplateContainer : WebControl, INamingContainer
{
private BarChart _parent;
public TitleTemplateContainer(BarChart parent)
{
_parent = parent;
```
