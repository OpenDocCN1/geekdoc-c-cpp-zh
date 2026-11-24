its first version, ASP.NET has implemented a built-in algorithm that prevents name conflicts on hierarchies of controls. As an example, think of a DataGrid control where the first cell of each column contains a text box. In your server template for the grid, you put a TextBox control with a given ID. However, that ID is going to be repeated for each row added to the grid.

An ASP.NET control that can contain child controls is and at risk of having conflicting IDs should be created as a naming container—that is, it should implement the INamingContainer (marker) interface. A naming container has an effect on the default algorithm used for ID generation.

Note A naming container is primarily a control that acts as a container for other controls. In doing so, the naming container generates a sort of virtual namespace so that ASP.NET roots the actual ID of contained controls in the ID of the naming container.

To fully understand the role and importance of naming containers, consider the following example. Imagine you have a composite control, such as a user control, that includes a child control like a button. Entirely wrapped by the user control, the button is not directly accessible by the page code and can’t be given a distinct and per-instance ID. In the end, the ID of the button is hard-coded in the outermost control that creates it.

What happens when two or more instances of the composite control are placed on a page? Are you going to have two button child controls with the same ID? This is exactly what will happen unless you configure the composite control to be a naming container. A naming container is taken seriously by ASP.NET when it generates IDs automatically to avoid conflicts.

To see the ASP.NET ID autogeneration mechanism in action, consider the following code fragment. It features an ASP.NET Repeater control—a data-bound control whose content consists of repeating the item template for each object in a bound collection. (Data binding is the topic of Chapter 10, “Data Binding.”)

```
<ul>
<asp:Repeater runat="server" ID="Repeater1">
    <ItemTemplate>
        <li><span id="Element">
        <%# DataBinder.Eval(Container.DataItem, "CustomerID") %>
        </span></li>
    </ItemTemplate>
</asp:Repeater>
</ul>
```

You populate the Repeater control using the following sample code:

```
protected void Page_Load(object sender, EventArgs e)
{
    // Load some data into the Repeater
    var customers = new Object[] {
        new { CustomerID = "ALFKI" },
        new { CustomerID = "ANATR" },
        new { CustomerID = "BOTTM" }
    };
}
```