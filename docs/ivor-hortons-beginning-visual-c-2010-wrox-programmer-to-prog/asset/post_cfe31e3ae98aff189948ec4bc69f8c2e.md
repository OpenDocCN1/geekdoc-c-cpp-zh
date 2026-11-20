
The code for the dialog class is part of the project and is defined in the PenDialog.h header file. However, there are no instances of the PenDialog class anywhere at the moment, so to use the dialog you must create one. You will create a PenDialog object in the Form1 class; add an #include directive for PenDialog.h to Form1.h. Add a new private variable of type PenDialog^ to the Form1 class with the name penDialog and initialize it in the Form1 constructor to gcnew PenDialog().

You need a way to get information about which radio button is checked from the PenDialog object. One way to do this is to add a public property to the class to make the information available. It can be a read-only property, so you need only to implement get() for the property. The code that the Windows Form Designer generates is delimited by a #pragma region and a #pragma endregion directive, and you should not modify this manually or add in your own code. Add the following code to the PenDialog class definition immediately after the #pragma endregion directive:

```
public: property float PenWidth
{
    float get()
    {
        if (penWidthButton1->Checked)
            return 1.0f;
        if (penWidthButton2->Checked)
            return 2.0f;
        if (penWidthButton3->Checked)
            return 3.0f;
        if (penWidthButton4->Checked)
            return 4.0f;
        if (penWidthButton5->Checked)
            return 5.0f;
        return 6.0f;
    }
}
```

The System::Drawing::Pen class defines a pen where the pen width is a floating-point value; hence, the PenWidth property is floating-point.

Now that the dialog is complete, and you have a Form1 member that references a dialog object, you need a mechanism to open the dialog. Another toolbar button on the Form1 window is a good choice.

## Displaying the Dialog

You need a bitmap to display on the new toolbar button. Switch to the Resource View, right-click the Bitmap folder, and click Insert Bitmap. Set the Height and Width property values for the bitmap to 16, the Filename property value to penwidth.bmp, and the ID to IDB_PENWIDTH. You can now create a bitmap of your choosing to represent a line width; I'll use a symbol that looks like a pen drawing a line, as in MFC Sketcher.

In the Design window for Form1.h, add a separator to the toolbar, followed by a new toolbar button. Change the (name) property value to penWidthButton and the ToolTipText property value to Change pen width. Set the image for the new button to penwidth.bmp, and then create a Click event handler for the toolbar button by double-clicking the Click event in its Properties window. You can add the following code to the new event handler to display the pen dialog:

```
private: System::Void PenWidthButton_Click(
                 System::Object^  sender, System::EventArgs^  e)
{
    if(penDialog->ShowDialog() == System::Windows::Forms::DialogResult::OK)
    {
        // Get the pen width ...
    }
}
```

Calling ShowDialog() for the PenDialog object displays the dialog. Because it is a modal dialog, it remains visible until a button is clicked to close it. The ShowDialog() function returns a value that is an enumeration from the System::Windows::Forms::DialogResult enumeration. This enumeration defines the following enumerator values:

- None, OK, Cancel, Abort, Retry, Ignore, Yes, No

These provide for a variety of buttons being identified to close a dialog, and you can set any of these values from the drop-down list of values for the DialogResult property of a button. You must fully qualify the DialogResult type name here because the Form1 class has an inherited member with the name DialogResult.

You need somewhere to record the current pen width in the Form1 class, so add a private penWidth variable of type float to the class and initialize it to 1.0f in the constructor. You can now replace the comment in the preceding Click event handler with the following:

```
penWidth = penDialog->PenWidth;
```

This will set the current pen width to the value returned by the PenWidth property for the dialog.

All that remains to do is to implement creating and drawing elements with a given pen width.

## Creating Elements with a Pen Width

This will involve modifying the constructor in each of the derived element classes. The modifications are essentially the same in each class, so I’ll just show how the Line class constructor changes, and you can do the rest.

The changes to the Line class constructor to allow for different pen widths are as follows:

```
Line(Color color, Point start, Point end, float penWidth)
{
    pen = gcnew Pen(color, penWidth);
    this->color = color;
    position = start;
    this->end = end;
    Size(start);
    bounds = System::Drawing::Rectangle(Math::Min(position.X, end.X),
                                        Math::Min(position.Y, end.Y),
                                        Math::Abs(position.X - end.X), Math::Abs(position.Y - end.Y));
}
```

```
boundRect.Inflate(safe_cast<int>(penWidth), safe_cast<int>(penWidth));
}
```

The only changes are to add an extra parameter to the Line constructor, to use the Pen constructor that accepts a second argument of type float that specifies the pen width, and to increase the size of the bounding rectangle by the penWidth argument value. Make the same change to the constructors for the other element classes.

Because you have changed the parameter list for the element class constructors, you must change the MouseMove event handler that creates elements:

```
private: System::Void Form1_MouseMove(System::Object^ sender,
System::Windows::Forms::MouseEventArgs^ e)
{
if (drawing)
{
if(tempElement)
Invalidate(tempElement->Bounds); // The old element region
switch(elementType)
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
if(tempElement)
safe_cast<Curve^>(tempElement)->Add(e->Location);
else
tempElement = gcnew Curve(color, firstPoint, e->Location, penWidth);
break;
} // Rest of the code as before...
}
```

You should now have CLR Sketcher with pen widths fully working, as Figure 18-21 illustrates.

## Using a Combo Box Control

You can add a combo box to the toolbar in the Form1 Design window to provide a way to enter a line style. ComboBox is an option in the list that displays when you click the down arrow for the toolbar item that adds new entries in the Design window. You can customize this option to do what you want.

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1150_0.png)

FIGURE 18-21

Set the DropDownStyle property to DropDownList; the effect of this is to only allow values to be selected from the list. A value of DropDown allows any value to be typed in the combo box. Change (name) to something more relevant, such as lineStyleComboBox. You want to add a specific set of items to be displayed in the combo box, and the items property holds these. Select the Items property, click (Collection) in the value column, and select the ellipsis at the right to open the String Collection Editor dialog. You can then enter strings, as shown in Figure 18-22.

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1151_0.png)

FIGURE 18-22

These are the entries that will be displayed in the drop-down for the combo box; they are indexed from 0 to 4.

Because the default size for the combo box is not as wide as you need for the longest string, change the value of the Size property to 150,25. You can also change the FlatStyle property to Standard, so that the combo box will be more visible on the toolbar. You can set the ToolTipText property to Choose line style.

At present the combo box will not show anything when it is first displayed, but you can fix that in the Form1 constructor. Add the following line of code to the constructor after the // TODO comment:

```
lineStyleComboBox->SelectedIndex = 0;
```

The SelectedIndex property determines which of the entries in the Items collection is displayed in the combo box, and because the entries in the combo box Items property collection are indexed from 0, this causes the first entry to be displayed initially. That will continue to be the entry displayed until you select a new entry from the combo box, so the combo box will always show the currently selected line width.

You need somewhere to store the current line style, so add a private member, lineStyle, to the Form1 class of type System::Drawing::Drawing2D::DashStyle. This is an enum type used by the Pen class to specify a style for drawing lines. If you add a using directive for the System::Drawing::Drawing2D namespace, you can specify the type for LineStyle as just DashStyle.

The DashStyle enum defines the members Solid, Dash, Dot, DashDot, DashDotDot, and Custom. The meaning for the first five are obvious. The Custom style gives you complete flexibility in specifying a line style as virtually any sequence of line segments and spaces of differing lengths that you want. You specify how the line style is to appear by setting the DashPattern property for the Pen object. You specify the pattern with an array of float values that specify the lengths of the line segments and intervening spaces. Here’s an example:

```
array<float>^ pattern = {5.0f, 3.0f};
pen->DashPattern = pattern;
```
