```
// Create a font, set of brushes, and a pen.
Drawing::Font* oFont = new Drawing::Font("Arial", 12);
SolidBrush* oBrush = new SolidBrush(Color::Black);
Pen* oPen = new Pen(Color::LightGreen, 5);
SolidBrush* oForeBrush = new SolidBrush(Color::Red);
SolidBrush* oBackBrush = new SolidBrush(Color::Blue);
Pen* oBrushPen = new Pen(Color::Red, 2);
```

```
// Create a pointer to the graphics routines.
Graphics* g = e->Graphics;
```

```
// Create some drawing primitives.
Drawing::Icon* oIcon = SystemIcons::get_Application();
Bitmap* oBitmap = new Bitmap("ColorBlk2.bmp");
```

```
// Select the proper drawing mode.
switch (_DrawSelect)
{
case 1:
// Draw the standard icons.
g->DrawIcon(oIcon, 4, 4);
g->DrawString("Application", oFont, oBrush, PointF(40, 4));
oIcon = SystemIcons::get_Hand();
g->DrawIcon(oIcon, 4, 38);
g->DrawString("Hand", oFont, oBrush, PointF(40, 38));
break;

case 2:
// Draw a graphic normal size.
g->DrawImage(oBitmap, 4, 4, oBitmap->Width, oBitmap->Height);
break;

case 3:
// Draw a graphic that fills the client rectangle.
g->DrawImage(oBitmap, ClientRectangle);
break;

case 4:
// Fill the client area with a single color.
g->FillRectangle(oBackBrush, ClientRectangle);
}
```