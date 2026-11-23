To read attached properties that are assigned to elements, you can use the VisualTreeHelper to iterate every element in the hierarchy and try to read its attached properties. The VisualTreeHelper is used to read the visual tree of the elements during runtime. The method GetChildrenCount returns the count of the child elements. To access a child, you can use the method GetChild and pass the index for an element with the second argument. This method then returns the element. The implementation of the GetChildren method returns elements only if they are of type FrameworkElement (or derived thereof), and if the predicate passed with the Func argument returns true (code file AttachedProperty/MainPage.xaml.cs):

```
private IEnumerable<FrameworkElement> GetChildren(FrameworkElement element,
    Func<FrameworkElement, bool> pred)
{
    int childrenCount = VisualTreeHelper.GetChildrenCount(rootElement);
    for (int i = 0; i < childrenCount; i++)
    {
        var child = VisualTreeHelper.GetChild(rootElement, i) as FrameworkElement;
        if (child != null && pred(child))
        {
            yield return child;
        }
    }
}
```

The method GetChildren is now used from within the constructor of the page to add all elements with an attached property to the ListBox control (code file AttachedProperty/MainPage.xaml.cs):

```
public MainPage()
{
    InitializeComponent();
    MyAttachedPropertyProvider.SetMySample(button1, "sample value");
    foreach (var item in GetChildren(grid1, e =>
    MyAttachedPropertyProvider.GetMySample(e) != string.Empty)
    {
        list1.Items.Add(
        $"{item.Name}: {MyAttachedPropertyProvider.GetMySample(item)}");
    }
}
```

When you run the application, you see the two button controls in the ListBox with these values:

+   button: sample value
+   button2: 42

> NOTE Later in this chapter in the section “Layout Panels,” you can see attached properties with many container controls such as Canvas, Grid, and RelativePanel.

# Markup Extensions

With markup extensions you can extend XAML with either element or attribute syntax. If an XML attribute contains curly brackets, that’s a sign of a markup extension. Often markup extensions with attributes are used as shorthand notation instead of using elements.

One example of such a markup extension is StaticResourceExtension, which finds resources. Here’s a resource of a linear gradient brush with the key gradientBrush (code file MarkupExtensions/MainPage.xaml):

```
<Page.Resources>
    <LinearGradientBrush x:Key="gradientBrush" StartPoint="0.5, 0.0"
        EndPoint="0.5, 1.0">
```