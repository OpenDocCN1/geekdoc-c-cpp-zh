
Both input arguments are passed down to an internal CreateControlHierarchy method, which is ultimately responsible for the creation of the bar chart:

```
int CreateControlHierarchy(IEnumerable dataSource, bool dataBinding)
{
    // Get the data to display (either from data source or viewstate)
    if (dataSource == null)
    {
        RenderEmptyControl();
        return 0;
    }

    // Start building the hierarchy of controls
    Table t = new Table();
    Controls.Add(t);

    // Add the header row with the caption
    CreateTitle(t);

    // Add the subtitle row
    CreateSubtitle(t);

    // Add bars
    int totalItems = CreateAllItems(t, dataSource, dataBinding);
    return totalItems;
}
```

The control hierarchy is a table with two rows for the title and subtitle and other rows for the bars of the chart. CreateAllItems adds bar chart items and counts their number. This number is then returned and ends up in the view state.

```
int CreateAllItems(Table t, IEnumerable data, bool useDataSource)
{
    // Count how many items we add
    int itemCount = 0;

    // Clears the Items collection (creates it, if null)
    Items.Clear();

    // Scroll data items, and create table items
    foreach (object o in data)
    {
        // Create the match item object
        BarChartItemType itemType = BarChartItemType.Item;
        BarChartItem item = CreateBarChartItem(t,
            itemType, o, useDataSource);

        // Add the newly created object to the Items collection
        _items.Add(item);

        // Increase the counter
        itemCount++;
    }

    // Return how many items we have into the viewstate (for postbacks)
    return itemCount;
}
```

For each bound item, the method creates a `BarChartItem` object and adds it to the `Items` collection. We'll discuss the `BarChartItem` class in a moment.

Note that you use `Items.Clear` to clear the collection and `_items.Add` to add a new bar chart item to the collection. The `Items` property is implemented as follows:

```
private BarChartItemCollection _items;
...
public virtual BarChartItemCollection Items
{
    get
    {
        if (_items == null)
            _items = new BarChartItemCollection();
        return _items;
    }
}
```

The property `Items` uses the `_items` variable as its storage medium. The first call to `Items.Clear` ensures that the collection is properly initialized. The second call to the same collection can go through the local variable to save a call to the `get` accessor of the `Items` property.

The `BarChartItem` class represents a bar in the chart and is defined as follows:

```
public class BarChartItem : TableRow
{
    private object _dataItem;
    private BarChartItemType _itemType;

    public BarChartItem(BarChartItemType itemType)
    {
        _itemType = itemType;
    }

    public object DataItem
    {
        get { return _dataItem; }
        set { _dataItem = value; }
    }

    public BarChartItemType ItemType
    {
        get { return _itemType; }
    }
}
```

The class inherits from `TableRow` (actually, a bar in the chart is a table row) and defines a couple of properties: `DataItem` and `ItemType`. The `DataItem` property references the data item in the bound data source associated with the corresponding item. For example, if the `BarChart` is bound to a `DataTable`, `DataItem` is bound to the `DataRow` that corresponds to a given bar.

ItemType, on the other hand, indicates the type of table row—such as a title, subtitle, or item. The item types are defined through an enumerated type:

```
public enum BarChartItemType
{
    Title,
    SubTitle,
    Item
}
```

The Items property groups a bunch of BarChartItem objects in a collection. The collection type is BarChartItemCollection:

```
public class BarChartItemCollection : Collection<BarChartItem>
{
}
```

Because bar chart item objects don't go to the view state, there's no need to implement IStateManager and add extra view-state management methods as we did previously for the hyperlink control.

## Adding Bound Data

With a composite data-bound control, you don't need to override the PerformDataBinding method. However, you should pay some attention to keeping neatly separated the code that builds the structure of the control and the code that adds data.

The CreateBarChartItem method creates a new table row and enriches it with a DataItem property. What's the content of the row? Looking at Figure 12-23, you can see that each table row has a cell for the label and a cell for the progress bar.

```
BarChartItem CreateBarChartItem(Table t, BarChartItemType itemType,
    object dataItem, bool useDataSource)
{
    // Create a new row for the outermost table
    var item = new BarChartItem(itemType);
    // Create cells for label and value
    var labelCell = CreateLabelCell(item);
    var valueCell = CreateValueCell(item);
    // Add the row to the table
    t.Rows.Add(item);
    // Handle the data object binding
    if (useDataSource)
    {
        // Get the data source object
        item.DataItem = dataItem;

        // Data bind the label
        BindLabelCell(labelCell, dataItem);
        BindValueCell(valueCell, dataItem);
    }

    // Return the fully configured row item
    return item;
}
```

CreateLabelCell and CreateValueCell add cells to the table row. Here is their implementation:

```
private TableCell CreateLabelCell(BarChartItem item)
{
    // Create and add the cell
    var cell = new TableCell();
    item.Cells.Add(cell);
    return cell;
}
```

```
private TableCell CreateValueCell(BarChartItem item)
{
    // Create and add the cell
    var cell = new TableCell();
    item.Cells.Add(cell);

    // Add the internal Labels
    var lblGraph = new Label();
    var lblText = new Label();

    cell.Controls.Add(lblGraph);
    cell.Controls.Add(new LiteralControl("<br>"));
    cell.Controls.Add(lblText);

    return cell;
}
```

The colored bar is represented with a label whose width is a percentage of the maximum value possible on the chart.

As you can see in the code of CreateBarChartItem, an if statement separates the creation of required child controls from the data binding. If the method is working in binding mode, the DataItem property is set on each bar chart item and the following two methods are called to add data to the child controls of the BarChart control:

```
private void BindLabelCell(TableCell cell, object dataItem)
{
    if (!String.IsNullOrEmpty(DataTextField))
    {
        string txt = DataBinder.GetPropertyValue(
            dataItem, DataTextField, DataTextFormatString);
        cell.Text = txt;
    }
}
```

```
private void BindValueCell(TableCell cell, object dataItem)
{
    // Bind the label for the graph
    var lblGraph = (Label) cell.Controls[0];
    object o = null;
    if (!String.IsNullOrEmpty(DataValueField))
        o = DataBinder.GetPropertyValue(dataItem, DataValueField);
    else
        return;

    var val = Convert.ToSingle(o);
    float valueToRepresent = 100 * val / Maximum;
    lblGraph.Width = Unit.Percentage(valueToRepresent);

    // Bind the label for the text
    var lblText = (Label) cell.Controls[2];
    lblText.Text = DataBinder.GetPropertyValue(
        dataItem, DataValueField, DataValueFormatString);
}
```

The data-binding process works in a way that is no different from what you saw earlier for other types of data-bound controls. The trickiest part here is the calculation of the width of the label that, when properly styled, generates the horizontal bar.

> Note: As you can see, no style properties are assigned when the control hierarchy is being built. Just as for other data-bound controls, style attributes are applied later in the control life cycle in the Render method, immediately before generating the control's markup.

## Events of the BarChart Control

The BarChart control also features a couple of events: BarChartCreated and BarChartDataBound. It is not coincidental that these two events mimic analogous events on the DataGrid control. Although far simpler, the BarChart is a control designed along the same guidelines that inspired the creation of the DataGrid control:

```
public event EventHandler<BarChartItemEventArgs> BarChartItemCreated;
protected event EventHandler<BarChartItemEventArgs> BarChartItemDataBound;
protected virtual void OnBarChartCreated(BarChartItemEventArgs e)
{
    if (BarChartItemCreated != null)
        BarChartItemCreated(this, e);
}

protected virtual void OnBarChartItemDataBound(BarChartItemEventArgs e)
{
    if (BarChartItemDataBound != null)
        BarChartItemDataBound(this, e);
}
```
