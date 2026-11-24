```
public sealed partial class GradientButton : Button
{
    public GradientButton()
    {
        this.InitializeComponent();
    }
}
```

The body of this class will be very much like the first GradientButton class except the instance constructor doesn't do anything except call InitializeComponent. There are no property-changed handlers. Here's how it looks in the DependencyPropertiesWithBindings project:

Project: DependencyPropertiesWithBindings / File: GradientButton.xaml.cs

```
public sealed partial class GradientButton : Button
{
    static GradientButton()
    {
        Color1Property =
            DependencyProperty.Register("Color1",
            typeof(Color),
            typeof(GradientButton),
            new PropertyMetadata(Colors.White));

        Color2Property =
            DependencyProperty.Register("Color2",
            typeof(Color),
            typeof(GradientButton),
            new PropertyMetadata(Colors.Black));
    }

    public static DependencyProperty Color1Property { private set; get; }

    public static DependencyProperty Color2Property { private set; get; }

    public GradientButton()
    {
        this.InitializeComponent();
    }

    public Color Color1
    {
        set { SetValue(Color1Property, value); }
        get { return (Color)GetValue(Color1Property); }
    }

    public Color Color2
    {
        set { SetValue(Color2Property, value); }
        get { return (Color)GetValue(Color2Property); }
    }
}
```

When first created, the GradientButton.xaml file has a root element that indicates the class derives