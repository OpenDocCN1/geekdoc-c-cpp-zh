![](bbox=[0.123, 0.082, 0.796, 0.382])

You can control what part is cropped with the HorizontalAlignment and VerticalAlignment properties.

Rectangle is very similar to Ellipse and also shares several characteristics with Border, although the properties have different names:

| Border | Rectangle |
| :--- | :--- |
| BorderBrush | Stroke |
| BorderThickness | StrokeThickness |
| Background | Fill |
| CornerRadius | RadiusX / RadiusY |

The big difference between Border and Rectangle is that Border has a Child property and Rectangle does not.

# The StackPanel

Panel and its derivative classes form the core of the Windows Runtime layout system. Panel defines just a few properties on its own, but one of them is Children, and that's crucial. A Panel derivative is the only type of element that supports multiple children.

This class hierarchy shows Panel and some of its derivatives:

```
Object
    DependencyObject
        UIElement
            FrameworkElement
                Panel
                    Canvas
                    Grid
```