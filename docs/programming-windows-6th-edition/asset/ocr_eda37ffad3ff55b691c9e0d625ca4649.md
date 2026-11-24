you can retrieve an item from the dictionary with an indexer:

```
FontFamily fntfam = this.Resources["FontFamily"] as FontFamily;
```

Now try this: Comment out the "fontFamily" entry in the BlankPage.xaml file, but add that item to the dictionary in the BlankPage constructor prior to the InitializeComponent call.

```
this.Resources.Add("FontFamily", new FontFamily("Times New Roman"));
```

When the XAML file is parsed by InitializeComponent, this object will be available within this XAML file.

At the time of this writing, the ResourceDictionary class does not define a public method that searches up the visual tree for dictionaries in ancestor classes. If you need something like that to search for resources in code, you can easily write it yourself by "climbing the visual tree" using the Parent property defined by FrameworkElement or the VisualTreeHelper class defined in the Windows.UI.Xaml.Media namespace. The Application object for the application is available from the static Application.Current property.

The predefined resources (such as the ApplicationPageBackgroundBrush referenced by the Grid don't seem to be programmatically enumerable. Nor are they documented. However, in Visual Studio you can see a list of the predefined brushes by clicking the Grid in the BlankPage.xaml file and viewing the available Background brush identifiers in the Properties view in the lower-right corner of Visual Studio.

After ApplicationPageBackgroundBrush, the next most important predefined resource identifier is ApplicationTextBrush, which is black in the light theme, and white in the dark theme. If you need a color to properly contrast with the background (as I will shortly), this is it. The ControlHighlightBrush is also convenient for a splash of color that contrasts with both the background and foreground.

# Resources Are Shared

Are resource objects truly shared among the elements that reference them? Or are separate instances created for each StaticResource reference?

Try inserting the following code after the InitializeComponent call in the SharedBrush.xaml.cs file:

```
TextBlock txtblk = (this.Content as Grid).Children[1] as TextBlock;
LinearGradientBrush brush = txtblk.Foreground as LinearGradientBrush;
brush.StartPoint = new Point(0, 1);
brush.EndPoint = new Point(0, 0);
```

This code references the LinearGradientBrush of the second TextBlock in the Children collection of the Grid and changes the StartPoint and EndPoint properties. Lo and behold, all the TextBlock elements referencing that LinearGradientBrush are affected: