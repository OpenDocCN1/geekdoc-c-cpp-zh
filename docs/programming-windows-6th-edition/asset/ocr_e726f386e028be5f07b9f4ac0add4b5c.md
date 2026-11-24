The code-behind file is similar to the previous program except that now it puts the items into wrapPanel:

```
Project: ColorWrap | File: BlankPage.xaml.cs (excerpt)
public sealed partial class BlankPage : Page
{
    public BlankPage()
    {
        this.InitializeComponent();

        IEnumerable<PropertyInfo> properties = typeof(Colors).GetTypeInfo().DeclaredProperties;

        foreach (PropertyInfo property in properties)
        {
            Color clr = (Color)property.GetValue(null);
            ColorItem clrItem = new ColorItem(property.Name, clr);
            wrapPanel.Children.Add(clrItem);
        }
    }
}
```

And here it is:

![](bbox=[0.13, 0.43, 0.8, 0.75])

# # The Canvas and Attached Properties

The final Panel derivative I’ll discuss in this chapter is the Canvas. In one sense, Canvas is the most “traditional” type of panel because it allows you to position elements at precise pixel locations. However, if you’ve scoured the properties defined by UIElement and FrameworkElement searching for a Location or Position or X or Y, you haven’t found one. Such a property does not exist