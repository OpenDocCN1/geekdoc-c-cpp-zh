
This specifies a dashed line for the `Pen` object `pen`, consisting of segments of length `5.0f` separated by spaces of length `3.0f`. The pattern you specify is repeated as often as necessary to draw a given line. Obviously, by specifying more elements in the array, you can define patterns as complicated as you like.

You need to know when an entry from the combo box is selected so that you can update the `lineStyle` member of the `Form1` class. An easy way to arrange this is to add a handler for the `SelectedIndexChanged` event for the Combo Box object; add this handler through the Properties window and implement it like this:

```
private: System::Void lineStyleComboBox_SelectedIndexChanged(
System::Object^ sender, System::EventArgs^ e)
{
switch (lineStyleComboBox->SelectedIndex)
{
case 1:
lineStyle = DashStyle::Dash;
break;
case 2:
lineStyle = DashStyle::Dot;
break;
case 3:
lineStyle = DashStyle::DashDot;
break;
case 4:
lineStyle = DashStyle::DashDotDot;
break;
default:
lineStyle = DashStyle::Solid;
break;
}
}
```

This just sets the value of `lineStyle` to one of the `DashStyle` enum values based on the value of the `SelectedIndex` property for the combo box object.

To draw elements with different line styles you must add another parameter of type `DashStyle` to each of the element constructors. First, add the following using directive to `Elements.h`:

```
using namespace System::Drawing::Drawing2D;
```

Here's how you update the Line class constructor to support drawing lines in different styles:

```
Line(Color color, Point start, Point end, float penWidth, DashStyle style)
{
pen = gcnew Pen(color, penWidth);
pen->DashStyle = style;
// Rest of the code for the function as before...
}
```

There's just one new line of code, which sets the `DashStyle` property for the pen to the property passed as the last argument to the constructor. Change the other element class constructors in the same way.

The last thing you must do is update the constructor calls in the mouse move event handler in the Form1 class:

```
private: System::Void Form1_MouseMove(System::Object^ sender,
System::Windows::Forms::MouseEventArgs^ e)
{
    if(drawing)
    {
        if(tempElement)
        Invalidate(tempElement->bound); // Invalidate old element area
        switch(elementType)
        {
        case ElementType::LINE:
        tempElement = gcnew Line(color, firstPoint, e->Location, penWidth,
        lineStyle);
        break;
        case ElementType::RECTANGLE:
        tempElement = gcnew Rectangle(color, firstPoint, e->Location, penWidth,
        lineStyle);
        break;
        case ElementType::CIRCLE:
        tempElement = gcnew Circle(color, firstPoint, e->Location, penWidth,
        lineStyle);
        break;
        case ElementType::CURVE:
        if(tempElement)
        safe_cast<Curve^>(tempElement)->Add(e->Location);
        else
        tempElement = gcnew Curve(color, firstPoint, e->Location, penWidth,
        lineStyle);
        break;
        }
        // Rest of the code for the function as before...
    }
}
```

If you recompile CLR Sketcher and run it again, the combo box will enable you to select a new line style for drawing elements. The line styles don't really work for curves because of the way they are drawn — as a series of very short line segments. With the other elements, the line styles look better if you draw with a pen width greater than the default.

## Creating Text Elements

Drawing text in CLR Sketcher will be similar to drawing text in MFC Sketcher. Selecting a Text menu item or clicking a text toolbar button will set `Text` as the element drawing mode, and in this mode clicking anywhere on the form will display a modal dialog that allows some text to be entered; closing the dialog with the OK button will display the text at the cursor position. There are many ramifications to drawing text, but in the interest of keeping the book to a modest weight, I'll limit this discussion to the basics.

Add a TEXT enumerator to the ElementType enum class, then add a Text menu item to the Elements menu, and a corresponding toolbar button in the Form1 Design window; you will need to create a bitmap resource for the button. Change the value of the (name) property for the menu item to textToolStripMenuItem if necessary, and create a Click event handler for it. You can also add a value for the ToolTipText property for the menu item and the toolbar button. You can create a bitmap for the toolbar button to indicate text mode, and select the Click event handler for the toolbar button to be the Click event handler for the menu item. You can implement the Click event handler like this:

```
private: System::Void textToolStripMenuItem_Click(
System::Object^ sender, System::EventArgs^ e)
{
elementType = ElementType::TEXT;
SetElementTypeButtonState();
}
```

The function just sets elementType to the ElementType enumerator that represents text drawing mode.

Update the SetElementTypeButtons() function to check the text button. You will need to update the DropDownOpening event handler for the tool strip to ensure that the new text menu item gets checked. Don’t forget to add a Text menu item to the context menu, too. This will involve amending the handler for the Opening event for the context menu to add the Text menu item, and set it as checked when appropriate.

## Drawing Text

You need to look into several things before you can make CLR Sketcher create and draw text. Let’s start with how you draw text. The Graphics class defines a DrawString() function for drawing text. There are several overloaded versions of this function, as described in the following table.

| FUNCTION | DESCRIPTION |
|---|---|
| DrawString(String^ str, Font^ font, Brush^ brush, PointF point) | Draws str at the position point using font, with the color determined by brush. Type Windows::Drawing::PointF is a point represented by coordinates of type float. You can use a PointF object as an argument in any of the functions for a PointF parameter. |
| DrawString(String^ str, Font^ font, Brush^ brush, float X, float Y) | Draws str at the position (X, Y) using font, with the color determined by brush. You can also use coordinate arguments of type int when you call this function. |
| DrawString(String^ str, Font^ font, Brush^ brush, RectangleF rect) | Draws `str` within the rectangle `rect` using `font`, with the color determined by `brush`. Type `Windows::Drawing::RectangleF` defines a rectangle with its position width and height specified by values of type `float`. You can use a `Rectangle` object as an argument in any of the functions for a `RectangleF` parameter. |
| DrawString(String^ str, Font^ font, Brush^ brush, PointF point, StringFormat^ format) | Draws `str` at the position `point` using `font`, with the color determined by `brush` and the formatting of the string specified by `format`. A `StringFormat` object determines the alignment and other formatting properties for a string. |
| DrawString(String^ str, Font^ font, Brush^ brush, float X, float Y, StringFormat^ format) | Draws `str` at the position `(X, Y)` using `font`, with the color determined by `brush` and the formatting of the string specified by `format`. |
| DrawString(String^ str, Font^ font, Brush^ brush, RectangleF rect, StringFormat^ format) | Draws `str` within the rectangle `rect` using `font`, with the color determined by `brush` and the formatting of the string determined by `format`. |

Clearly, you need to understand a bit about fonts and brushes in order to use the `DrawString()` function, so I’ll briefly introduce those before returning to how you can create and display Text elements.

## Creating Fonts

You specify the font to be used when you draw a string by a `System::Drawing::Font` object that defines the typeface, style, and size of the drawn characters. An object of type `System::Drawing::FontFamily` defines a group of fonts with a given typeface, such as “Arial” or “Times New Roman”. The `System::Drawing::FontStyle` enumeration defines possible font styles, which can be any of the following: Regular, Bold, Italic, Underline, and Strikeout.

You can create a `Font` object like this:
