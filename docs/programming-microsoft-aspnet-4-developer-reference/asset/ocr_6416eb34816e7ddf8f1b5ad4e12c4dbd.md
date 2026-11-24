A list control, on the other hand, provides a fixed and built-in template for each data item. List controls are customizable to some extent, but you can't change anything other than the text displayed. No changes to layout are supported. On the other hand, using a list control is considerably easier than setting up an iterative control, as you'll see in a moment. Defining templates requires quite a bit of declarative code, and if accomplished programmatically, it requires that you write a class that implements the ITemplate interface. A list control requires only that you go through a few data-binding properties.

Meanwhile, let's briefly meet each control. When they are properly customized and configured, there's no graphical structure—be it flat or hierarchical—that Repeater and DataList controls can't generate.

# The Repeater Control

The Repeater displays data using user-provided layouts. It works by repeating a specified ASP.NET template for each item displayed in the list. The Repeater is a rather basic templated data-bound control. It has no built-in layout or styling capabilities. All formatting and layout information must be explicitly declared and coded using HTML literals, CSS classes, and ASP.NET controls.

Table 10-4 lists the main properties exposed by the control, not counting those inherited from the base class WebControl.

# TABLE 10-4 Properties of the Repeater Control

| Property | Description |
|---|---|
| AlternatingItemTemplate | Template to define how every other item is rendered. |
| DataMember | The name of the table in the DataSource to bind. |
| DataSource | The data source that populates the items of the list. |
| DataSourceID | ID of the data source component to provide data. |
| FooterTemplate | Template to define how the footer is rendered. |
| HeaderTemplate | Template to define how the header is rendered. |
| Items | Gets a RepeaterItemCollection object—that is, a collection of RepeaterItem objects. Each element of the collection represents a displayed data row in the Repeater. |
| ItemTemplate | Template to define how items are rendered. |
| SeparatorTemplate | Template to define how the separator between items is to be rendered. |

For the most part, properties are the template elements that form the control's user interface. The Repeater populates the Items collection by enumerating all the data items in the bound data source. For each data-bound item (for example, a table record), it creates a