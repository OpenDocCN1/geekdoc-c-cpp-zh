```
StrokeThickness = 12,
StrokeLineJoin = PenLineJoin.Round,
HorizontalAlignment = HorizontalAlignment.Center,
VerticalAlignment = VerticalAlignment.Center,
Data = new PathGeometry
{
    M 0 0 C 100 0 50 50 L 50 50 M 0 50 L 100 100 " +
    "M 125 0 C 60 -100, 60 60, 125 50, 60 40, 60 110, 125 100 " +
    "M 150 0 L 150 100, 200 100 " +
    "M 225 0 L 225 100, 275 100 " +
    "M 300 50 A 25 50 0 1 0 300 49.9")
};
(this.Content as Grid).Children.Add(path);
}
```

```
Geometry PathMarkupToGeometry(string pathMarkup)
{
    string xaml =
        "<Path xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation">" +
        "xmlns:Data="" + pathMarkup + ""/></Path>";
    Path path = XamlReader.Load(xaml) as Path;
    // Detach the PathGeometry from the Path
    Geometry geometry = path.Data;
    path.Data = null!;
    return geometry;
}
```

Watch out when working with the Path class in code: the BlankPage.xaml.cs file that Visual Studio generates does not include a using directive for Windows.UI.Xaml.Shape where Path resides but does include a using directive for System.IO, which has a very different Path class for working with files and directories.

The magic method is down at the bottom. It assembles a tiny piece of legal XAML with Path as the root element and property-element syntax to enclose the string of Path Markup Syntax. Notice that the XAML must include the standard XML namespace declaration. If XamlReader.Load doesn't encounter any errors, it returns a Path with a Data property set to a PathGeometry. However, you can't use this PathGeometry for another Path unless you disconnect it from this Path, which requires setting the Data property of the returned Path to null.

# Styles

You've seen how brushes can be defined as resources and shared among elements. By far the most common use of resources is to define styles, which are instances of the Style class. A style is basically a collection of property definitions that can be shared among multiple elements. The use of styles not