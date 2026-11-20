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

# Creating Text Elements

Drawing text in CLR Sketcher will be similar to drawing text in MFC Sketcher. Selecting a Text menu item or clicking a text toolbar button will set `Text` as the element drawing mode, and in this mode clicking anywhere on the form will display a modal dialog that allows some text to be entered; closing the dialog with the OK button will display the text at the cursor position. There are many ramifications to drawing text, but in the interest of keeping the book to a modest weight, I'll limit this discussion to the basics.