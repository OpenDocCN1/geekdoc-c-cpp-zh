
Click here to view code image

```csharp
[Export(typeof(IWpfTextViewCreationListener))]
[ContentType("text")]
[TextViewRole(PredefinedTextViewRoles.Document)]
internal sealed class TextAdornment1Factory :
IWpfTextViewCreationListener
{
    /// <summary>
    /// Defines the adornment layer for the adornment.
    /// This layer is ordered
    /// after the selection layer in the Z-order
    /// </summary>
    [Export(typeof(AdornmentLayerDefinition))]
    [Name("TextAdornment1")]
    [Order(After =
    PredefinedAdornmentLayers.Selection,
    Before = PredefinedAdornmentLayers.Text)]
    [TextViewRole(PredefinedTextViewRoles.Document)]
    public AdornmentLayerDefinition
    editorAdornmentLayer = null;

    /// <summary>
    /// Instantiates a TextAdornment1 manager when a
    /// textView is created.
    /// </summary>
    /// <param name="textView">The <see
    /// cref="IWpfTextView"/> upon which the
    /// adornment should be placed</param>
    public void TextViewCreated(IWpfTextView textView)
    {
        new TextAdornment1(textView);
    }
}
```

And now, here is the viewport adornment factory.

Click here to view code image

```csharp
[Export(typeof(IWpfTextViewCreationListener))]
[ContentType("text")]
[TextViewRole(PredefinedTextViewRoles.Document)]
internal sealed class PurpleBoxAdornmentFactory :
IWpfTextViewCreationListener
{
    /// <summary>
    /// Defines the adornment layer for the scarlet
    /// adornment. This layer is ordered
    /// after the selection layer in the Z-order
    /// </summary>
    [Export(typeof(AdornmentLayerDefinition))]
    [Name("ViewportAdornment1")]
    [Order(After = PredefinedAdornmentLayers.Caret)]
    [TextViewRole(PredefinedTextViewRoles.Document)]
    public AdornmentLayerDefinition
    editorAdornmentLayer = null;

    /// <summary>
    /// Instantiates a ViewportAdornment1 manager when
    /// a textView is created.
    /// </summary>
    /// <param name="textView">The <see
    /// cref="IWpfTextView"/> upon which the
    /// adornment should be placed</param>
    public void TextViewCreated(IWpfTextView textView)
    {
        new ViewportAdornment1(textView);
    }
}
```

Note the different layer order defined by each via the Order attribute ([Order(After = PredefinedAdornmentLayers.Caret)] versus [Order(After = PredefinedAdornmentLayers.Selection, Before = PredefinedAdornmentLayers.Text)]).

## Managing Extensions and Updates

Before we detailed the editor extension points, we briefly mentioned the Extensions and Updates window. This dialog is launched via the Tools menu, Extensions and Updates. The user interface (UI) used by the extension manager is clean and simple (see Figure 16.6).

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_727_0.png)

FIGURE 16.6 The Visual Studio Extension and Updates Manager.

You can manage installed extensions, browse extensions available online, or view updates available to any currently installed extensions. The left pane selects the location/category of the extensions or updates you want to manage. The center pane provides a list of the appropriate extensions; from here you can disable or enable an extension and install or uninstall an extension. In Figure 16.6, you can clearly see all the extensions that were installed as a result of running the four different extension template projects. The right pane provides general information about the currently selected extension. Selecting Online in the left pane enables you to browse and install extensions that are hosted online (see Figure 16.7). You can post your own extensions online as well by visiting http://visualstudiogallery.msdn.microsoft.com/.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_728_0.png)

FIGURE 16.7 Finding extensions online.

### Note

The Visual Studio gallery and Visual Studio only fully support extensions packaged with VSIX. MSI-based extensions can be viewed here and installed, but Visual Studio can’t enable or disable them through this UI. VSI-based extensions are not supported at all via the Extensions and Updates window.

## Creating Your Own MEF-Based Editor Extension

You have now learned all the ingredients necessary to build your own extension. Let’s walk through a simple example, end to end, and build an extension that displays some basic code metrics in a window in the corner of the editor. Functionally, you need to accomplish the following:

- Compute the required code stats by parsing the currently loaded code file
- Expose a set of properties on a WPF user control to hold those metrics (and which also displays those metrics)
- Display the WPF user control as an editor viewport adornment

Because this involves creating a new adornment pegged to the editor’s viewport, you have the luxury of starting with the code produced for us by the Viewport Adornment template.

Create a new project called CodeMetricAdornment using the VSIX project template. Then add a new Editor Viewport Adornment item to the project and call it CodeMetricViewportAdornment. Finally, you will add a WPF user control titled CodeMetricDisplayControl. (If you are unfamiliar with WPF or XAML development in general, you may want to read through portions of Chapter 21, “Building WPF Applications.”)

Your baseline project structure should look like Figure 16.8.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_729_0.png)

FIGURE 16.8 Creating a new adornment project.

Now open the CodeMetricViewportAdornment class itself. Within the class, you add a field to hold a WPF user control object, and you get rid of the current Image field that the template code uses.

Click here to view code image

```csharp
private CodeMetricDisplayControl _displayControl = new CodeMetricDisplayControl();
```

We'll get to our code counting algorithm in a bit. Let's first focus on creating the content within our user control (CodeMetricDisplayControl). We need to display the three metrics and their three labels within the control; a grid works nicely for this.

Because the grid is already included by default as the root arrangement element of the control, you just need to tweak its display a bit. Add three rows and two columns to the grid.

Click here to view code image

```xml
<Grid>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="auto" />
        <ColumnDefinition Width="*" />
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
        <RowDefinition />
        <RowDefinition />
        <RowDefinition />
    </Grid.RowDefinitions>
</Grid>
```

Within the grid, add six TextBlock objects—three to hold the labels, and three to hold the actual counts.

Click here to view code image

```xml
<TextBlock Grid.Column="0" Grid.Row="0"
    VerticalAlignment="Center"
    x:Name="TextBlockLOC"
    Padding="5">Total Lines of Code:
</TextBlock>
<TextBlock Grid.Column="0" Grid.Row="1"
    x:Name="TextBlockComments"
    VerticalAlignment="Center"
    Padding="5">Comment Lines:</TextBlock>
<TextBlock Grid.Column="0" Grid.Row="2"
    x:Name="TextBlockWhitespace"
    VerticalAlignment="Center"
    Padding="5">Whitespace Lines:</TextBlock>
<TextBlock Grid.Column="1" Grid.Row="0"
    VerticalAlignment="Center">0</TextBlock>
<TextBlock Grid.Column="1" Grid.Row="1"
    VerticalAlignment="Center">0</TextBlock>
<TextBlock Grid.Column="1" Grid.Row="2"
    VerticalAlignment="Center">0</TextBlock>
```

Within the CodeMetricDisplayControl class, add a property for each of these integers as well.

Click here to view code image

```csharp
public partial class CodeMetricDisplayControl :
    UserControl
{
    private int _loc = 0; //total lines of code
    private int _whitespace = 0; //whitespace (empty) lines
    private int _comments = 0; //total lines that are comments

    public int LinesOfCode
    {
        get { return _loc; }
        set { _loc = value; Refresh(); }
    }

    public int CommentLines
    {
        get { return _comments; }
        set { _comments = value; Refresh(); }
    }

    public int WhitespaceLines
    {
        get { return _whitespace; }
        set { _whitespace = value; Refresh(); }
    }
}
```
