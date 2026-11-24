
The final page contains an input field of type text with an ID of TextBox1. The server environment, though, doesn't know anything about this element and might not be able to process server events for this element correctly. In other words, you should render the markup directly only for controls that output raw HTML that don't match ASP.NET controls and don't need to raise or handle server events such as postbacks or post-data-changed events. If you're going to write a server control that renders an HTML marquee or a table of data, writing to the control's text writer buffer is fine. If you're building a control that results from the composition of other controls, you're better off taking another approach—building the control tree programmatically.

## Building the Control Tree

When your control embeds constituent child controls, you have a composite control. In this case, it is recommended that you build the final tree of controls programmatically by overriding the CreateChildControls method defined on the Control class. You do this by adding all constituent controls to the Controls collection of the control being developed. Here's an example:

```csharp
protected override void CreateChildControls()
{
    // Clears child controls
    Controls.Clear();

    // Build the control tree
    CreateControlHierarchy();

    // Clear the view state of child controls
    ClearChildViewState();
}
```

ClearChildViewState is a method on the Control class that deletes the view-state information for all the server child controls. CreateControlHierarchy, on the other hand, is an arbitrary name and represents a user-defined method that builds the control's tree. You should feel free to replace that function with your own function or plain code. As a matter of fact, though, most ASP.NET built-in composite controls define a protected, overridable method with just that name. Here's a possible implementation for CreateControlHierarchy that creates a text box with a leading label. Note that not only is the name of CreateControlHierarchy arbitrary, but its prototype also is.

```csharp
protected void CreateControlHierarchy()
{
    // Add the label
    var lbl = new Label();
    lbl.Text = "Some text";
    Controls.Add(lbl);

    // Add a blank literal control for spacing
    Controls.Add(new LiteralControl("&nbsp;&nbsp;"));

    // Add the text box
    var txt = new TextBox();
    txt.Text = String.Empty;
    Controls.Add(txt);

    // Specifies that child controls have been created
    ChildControlsCreated = true;
}
```

The ultimate goal of CreateControlHierarchy is populating the Controls collection of the current control with all child controls in the proper position in the final hierarchy. The ChildControlsCreated Boolean property is defined on the Control class and indicates whether all child controls have been created or not.

For a composite control, you don't need to override the Render method, but it is recommended that you implement the marker interface INamingContainer to facilitate ASP.NET's ability to recognize postback events caused by any child control.

Finally, a method that is worth mentioning regarding composite controls is EnsureChildControls. This method checks whether all child controls have been created and, if not, it re-creates them. How does the control know about that? It simply reads the value of the ChildControlsCreated Boolean property and calls CreateChildControls if all child controls haven't been created. The following code snippet illustrates the behavior of EnsureChildControls:

```csharp
protected virtual void EnsureChildControls()
{
    if (!ChildControlsCreated)
    {
        try
        {
            CreateChildControls();
        }
        finally
        {
            ChildControlsCreated = true;
        }
    }
}
```

## The SimpleGaugeBar Control

To get a grip on building new ASP.NET controls, let's create a control with a limited state but a significant rendering engine. The control, named SimpleGaugeBar, is a simple, non-data-bound gauge bar that you can use to implement a rating system that represents the progress made for certain tasks. Generally, it can be used to give a friendly user interface to measurable quantities.

## Defining the Object Model

A gauge control needs to have at least two properties—one to indicate the value being rendered, and one that provides the scale. In addition, you can also give users a chance to control the ruler and the descriptive text for the gauge. Table 12-2 lists the properties of a gauge control.

| Property | Description |
|---|---|
| FormatString | Formats the string that the control will render alongside the bar. The string can contain up to two placeholders. The first placeholder is set with the value; the second placeholder is set with scale. The default string has the following form: {0} / {1}. |
| GridLines | Indicates whether vertical delimiters should be displayed to mark notches. |
| Maximum | Indicates the maximum value the gauge can represent. It's set to 100 by default. |
| Segments | Indicates the number of notches to draw on the gauge ruler. It's set to 4 by default. |
| Value | Indicates the value to represent. It's set to 0 by default, and it cannot be higher than the scale. |

The setter method of the Value property adjusts any value provided that exceeds the current Maximum. The value stored in Maximum is the highest value you can assign to Value. The format string should be formed using two parameters in a fixed order: Value and Maximum. In the format string, you can use any HTML formatting and even reference the parameters in the reverse order. The following code snippet shows possible ways of setting the format string:

```csharp
GaugeBar1.FormatString = "{0} ({1})";
GaugeBar2.FormatString = "Maximum is {1}. Value is <b>{0}</b>{2}";
```

The SimpleGaugeBar control has no methods and doesn't fire any events.

## Implementing the Object Model

Internally, the control renders the gauge using an HTML table. The Value and Maximum pair are translated as percentages, and the ruler is drawn using table cells. Figure 12-1 shows the control within the Microsoft Visual Studio designer.

![](img/d5885b58b7e505fdf2c39c12f41dce6f_546_0.png)

FIGURE 12-1 The SimpleGaugeBar control in action in the Visual Studio designer.

The notches on the ruler are obtained simply by adding as many cells to the underlying table as there are units in the Segments property. The following listing shows the implementation of the control properties:

```csharp
public class SimpleGaugeBar : CompositeControl
{
    private int _dividerCell;

    public SimpleGaugeBar()
    {
    }

    // Gets and sets the value to represent in the gauge bar
    public float Value
    {
        get
        {
            var o = ViewState["Value"];
            if (o == null)
                return 0;
            return (float) o;
        }
        set
        {
            ViewState["Value"] = value;
            if (value > Maximum)
                ViewState["Value"] = Maximum;
        }
    }

    // Gets and sets the maximum value representable in the gauge bar
    public float Maximum
    {
        get
        {
            var o = ViewState["Maximum"];
            if (o == null)
                return 100;
            return (float) o;
        }
        set { ViewState["Maximum"] = value; }
    }

    // Number of segments to divide the bar into
    public int Segments
    {
        get
        {
            var o = ViewState["Segments"];
            if (o == null)
                return 4;
            return (int) o;
        }
        set
        {
            ViewState["Segments"] = value;
            if (value < 1)
                ViewState["Segments"] = 1;
        }
    }

    // Gets and sets the pattern to format the value in the gauge bar
    public string FormatString
    {
        get
        {
            var o = ViewState["FormatString"];
            if (o == null)
                return "<b>{0}</b> / <b>{1}</b>";
            return (string) o;
        }
        set { ViewState["FormatString"] = value; }
    }

    // Gets and sets whether the gauge bar has grid lines
    public bool GridLines
    {
        get
        {
            var o = ViewState["GridLines"];
            if (o == null)
                return true;
            return (bool) o;
        }
        set { ViewState["GridLines"] = value; }
    }
}
```
