```
```cpp
boundRect.Inflate(safe_cast<int>(penWidth), safe_cast<int>(penWidth));
}
```
```

The only changes are to add an extra parameter to the Line constructor, to use the Pen constructor that accepts a second argument of type float that specifies the pen width, and to increase the size of the bounding rectangle by the penWidth argument value. Make the same change to the constructors for the other element classes.

Because you have changed the parameter list for the element class constructors, you must change the MouseMove event handler that creates elements:

```
```cpp
private: System::Void Form1_MouseMove(System::Object^ sender,
System::Windows::Forms::MouseEventArgs^ e) {
if (drawing)
{
if (tempElement)
Invalidate(tempElement->Bounds); // The old element region
switch (elementType)
{
case ElementType::LINE:
tempElement = gcnew Line(color, firstPoint, e->Location, penWidth);
break;
case ElementType::RECTANGLE:
tempElement = gcnew Rectangle(color, firstPoint, e->Location, penWidth);
break;
case ElementType::CIRCLE:
tempElement = gcnew Circle(color, firstPoint, e->Location, penWidth);
break;
case ElementType::CURVE:
if (tempElement)
safe_cast<Curve^>(tempElement)->Add(e->Location);
else
tempElement = gcnew Curve(color, firstPoint, e->Location, penWidth);
break;
} // Rest of the code as before...
}
}
```
```

You should now have CLR Sketcher with pen widths fully working, as Figure 18-21 illustrates.

# Using a Combo Box Control

You can add a combo box to the toolbar in the Form1 Design window to provide a way to enter a line style. ComboBox is an option in the list that displays when you click the down arrow for the toolbar item that adds new entries in the Design window. You can customize this option to do what you want.

![](bbox=[0.51, 0.69, 0.93, 0.91])

FIGURE 18-21