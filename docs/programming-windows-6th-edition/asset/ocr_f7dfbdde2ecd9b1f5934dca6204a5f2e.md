```
this.InitializeComponent();

Uri uri = new Uri("http://www.charlespetzold.com/pw6/PetzoldJersey.jpg");
BitmapImage bitmap = new BitmapImage(uri);
Image image = new Image();
Image.Source = bitmap;
contentGrid.Children.Add(image);
}
```

Setting a Name of "contentGrid" on the Grid is not strictly necessary for accessing the Grid from code. The Grid is actually set to the Content property of the Page, so rather than accessing the Grid like so:

```
contentGrid.Children.Add(image);
```

you can do it like this:

```
Grid grid = this.Content as Grid;
grid.Children.Add(image);
```

In fact, the Grid isn't even necessary in such a simple program. You can effectively remove the Grid from the visual tree by setting the Image directly to the Content property of the Page:

```
this.Content = image;
```

The Content property that Page inherits from UserControl is of type UIElement, so it can support only one child. Generally the child of the Page is a Panel derivative that supports multiple children, but if you need only one child, you can use the Content property of the Page directly.

It's also possible to make a hybrid of the XAML and code approaches: to instantiate the Image element in XAML and create the BitmapImage in code, or to instantiate both the Image element and BitmapImage in XAML and then set the UriSource property of BitmapImage from code. I've used the first approach in the HelloLocalImageCode project, which has an Images directory with the Greeting.png file. The XAML file already contains the Image element, but it doesn't reference an actual bitmap.

Project: HelloLocalImageCode File: BlankPage.xaml (excerpt)

```
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Image Name="image"
           Stretch="None" />
</Grid>
```

The code-behind file sets the Source property of the Image element in a single line:

Project: HelloLocalImageCode File: BlankPage.xaml.cs (excerpt)

```
public sealed partial class BlankPage : Page
{
    public BlankPage()
    {
        this.InitializeComponent();
        image.Source = new BitmapImage(new Uri("ms-appx:///Images/Greeting.png"));
    }
}
```