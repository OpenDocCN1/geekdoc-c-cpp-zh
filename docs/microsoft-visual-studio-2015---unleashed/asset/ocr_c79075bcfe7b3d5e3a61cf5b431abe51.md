```
//Create the pen and brush to color the box behind
the A's
Brush brush = new
SolidColorBrush(Color.FromArgb (0x20, 0x00,
0x00, 0xff));
brush.Freeze();
Brush penBrush = new SolidColorBrush(Colors.Red);
penBrush.Freeze();
Pen pen = new Pen(penBrush, 0.5);
pen.Freeze();

_brush = brush;
_pen = pen;
}
```

# Editor Viewport Adornment

The viewport adornment project is similar to the text adornment project, but it applies to a different layer of the editor (one where the text does not reside, which is a small but important distinction). Adorning the viewport in this fashion enables you to introduce visuals within the editor that aren’t tied to any particular piece of text and can float in front of or in back of the text layer.

The sample effect produced by this template places a simple purple box in the upper-right corner of the editor (see Figure 16.5).

![](bbox=[0.117, 0.445, 0.882, 0.8])

FIGURE 16.5 Example of Editor Viewport Adornment

Structurally, the code differs only slightly from the code for the text adornment sample. The adornment class (ViewportAdornment1) uses the same WPF brush objects to paint its adornment. The key difference is the visual layer used by the factory class (ViewportAdornment1Factory). To compare and contrast the two, first examine the previous project's factory.