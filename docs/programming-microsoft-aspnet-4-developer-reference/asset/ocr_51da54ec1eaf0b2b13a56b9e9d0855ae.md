TitleTemplate property refers to the title item; so the internal method to modify is CreateTitle. Here's the updated version:

```
private void CreateTitle(Table t)
{
    // Create the table row
    var item = new BarChartItem(BarChartItemType.Title);
    t.Rows.Add(item);

    // Add the title cell
    var cell = new TableCell();
    cell.ColumnSpan = BarChart.ColumnsCount;
    item.Cells.Add(cell);

    // Decide between plain string and template
    if (TitleTemplate != null)
    {
        _titleTemplateContainer = new TitleTemplateContainer(this);
        TitleTemplate.InstantiateIn(_titleTemplateContainer);
        cell.Controls.Add(_titleTemplateContainer);
    }
    else
        cell.Text = Title;

    // Must call DataBind to enable #-expression on templates
    item.DataBind();
}
```

You check whether a template for the title item is defined; if it is not, you just set the Text property of the title cell with the contents of the Title property. Otherwise, you get an instance of the template container type and use it as the input argument of the InstantiateIn method—the only method on the ITemplate interface. When done, you add the template container to the control hierarchy—in this case, to the Controls collection of the title cell.

A fundamental further step is required to enable the template to successfully process data-bound expressions. You must place a call to DataBind on the title item. Data-bound expressions, in fact, are evaluated only after a call to DataBind is made that involves the parent control that hosts the expression. Without the DataBind call, templates will work correctly but won't display any <%# ... %> expression.

# Summary

ASP.NET provides a wealth of server controls from which you can likely choose exactly the control you are looking for. If this is not the case, and the control simply doesn't exist, you can create your own control from the ground up or by extending an existing control, and