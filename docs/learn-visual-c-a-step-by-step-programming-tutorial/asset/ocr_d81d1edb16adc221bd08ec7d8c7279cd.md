```
}
set
{
    widgetColor = value;
}
}
```

In this snippet, widgetColor is now a local variable representing the Widget color. This variable cannot be accessed directly. The get method is used to determine the widget color, while the set method is used to provide a color value.

For the WidgetSize property in our Widget class, we can use: private int widgetSize;

```
public int WidgetSize
{
    get
    {
        return widgetSize;
    }
    set
    {
        widgetSize = value;
    }
}
```

Go to the Widget.cs file, remove the property variable declarations and add the accessor methods. The file should appear as: class Widget

```
{
    private string widgetColor;
    public string WidgetColor
    {
        get
        {
            return widgetColor;
        }
        set
        {
            widgetColor = value;
        }
    }
}
```

```
private int widgetSize;
```