
| CONSTANT | MEANING |
| :--- | :--- |
| DT_LEFT | Text is aligned with the left of the rectangle. |
| DT_CENTER | Text is centered horizontally in the rectangle. |
| DT_RIGHT | Text is aligned with the right of the rectangle. |
| DT_TOP | Text is aligned with the top of the rectangle. |
| DT_VCENTER | Text is centered vertically in the rectangle. This is used only with DT_SINGLELINE. |
| DT_BOTTOM | Text is aligned with the bottom of the rectangle. This is used only with DT_SINGLELINE. |
| DT_SINGLELINE | Text is displayed on a single line. CR and LF do not break the line. |
| DT_NOCLIP | Inhibits clipping of the text, and drawing is faster. |
| DT_WORDBREAK | The string will be broken between words if it would otherwise extend beyond the sides of the rectangle. |

Because the TextOut() function doesn't use a pen, it isn't affected by setting the drawing mode of the device context. This means that the raster operations (ROP) method that you use to move the elements leaves temporary trails behind when applied to text. Remember that you used the SetROP2() function to specify the way in which the pen would logically combine with the background. By choosing R2_NOTXORPEN as the drawing mode, you could cause a previously drawn element to disappear by redrawing it — it would then revert to the background color and thus become invisible. Fonts aren't drawn with a pen, so it won't work properly with the text elements. You'll see how to fix this problem a little later in this chapter.

## Moving a CText Object

The Move() function for a CText object is simple:

```
void CText::Move(const CSize& size)
{
    m_EnclosingRect += size;        // Move the rectangle
}
```

All you need to do is alter the enclosing rectangle by the distance specified in the size parameter.

To fix the trails problem when moving a text element, you have to treat it as a special case in the MoveElement() function in the CSketcherView class. Providing an alternative move mechanism for text elements requires that you can discover when the m_pSelected pointer contains the address of a CText object. The typedef operator in native C++ that you met back in Chapter 2 can help with this. By comparing the expression `typeid(*m_pSelected)` with `typeid(CText)`, you can determine whether or not `m_pSelected` is pointing to a `CText` object. To be able to use the `typeid` operator in your code, you must change the Enable Run-Time Type Information property value for the project to `Yes (/GR)`. You can open the project's Properties dialog by pressing Alt+F7; you will find the property to change by selecting Configuration Properties > C/C++ > Language in the left pane of the dialog.

Here's how you can update the `MoveElement()` function to eliminate the trails when moving text:

```
void CSketcherView::MoveElement(CClientDC* aDC, CPoint& point)
{
    CSize distance = point - m_CursorPos;    // Get move distance
    m_CursorPos = point;    // Set current point as last for next time

    // If there is an element selected, move it
    if(m_pSelected)
    {
        // If the element is text used this method...
        if (typeid(*m_pSelected) == typeid(CText))
        {
            CRect oldRect=m_pSelected->GetBoundRect();    // Get old bound rect
            aDC.LPtoDP(&oldRect);    // Convert to client coords
            m_pSelected->Move(distance);    // Move the element
            InvalidateRect(oldRect);    // Invalidate combined area
            UpdateWindow();    // Redraw immediately
            m_pSelected->Draw(aDC,m_pSelected);    // Draw highlighted
            return;
        }

        // ...otherwise, use this method
        aDC.SetROP2(R2_NOTXORPEN);
        m_pSelected->Draw(aDC,m_pSelected);    // Draw the element to erase it
        m_pSelected->Move(distance);    // Now move the element
        m_pSelected->Draw(aDC,m_pSelected);    // Draw the moved element
    }
}
```

When `m_pSelected` points to a text element, you obtain the bounding rectangle for the old element before moving the element to its new position, and convert the rectangle to client coordinates, because that's what `InvalidateRect()` expects. After the move, you call `InvalidateRect()` to redraw the rectangle where the element used to be.

You can see that the code for invalidating the rectangles that you must use for moving the text is a little less elegant than the ROP code that you use for all the other elements. It works, though, as you'll see for yourself if you make this modification, and then build and run the application. Because you use the `typeid` operator for testing the type, you must add an `#include` directive for the `typeinfo` header to `SketcherView.cpp`. This header provides the definition for the `type_info` class, and you need this because the `typeid` operator returns a reference to a `const type_info` object.

For the program to compile successfully, you need to add a #include directive for TextDialog.h to the SketcherView.cpp file. You should now be able to produce annotated sketches using multiple scaled and scrolled views, such as the ones shown in Figure 18-19.

![](img/285328c3dc38864544b261ce1963585c_1146_0.png)

FIGURE 18-19

You can see that the text does not scale along with the shapes. You could scale the text by adjusting the font size in the device context based on the scale. Of course, you would have to adjust the rectangle enclosing the text when you draw it, too.

## DIALOGS AND CONTROLS IN CLR SKETCHER

There is a full range of dialogs and controls available for use in a CLR program, but the procedure for adding them to an application is often different from what you have seen in the MFC version of Sketcher. Extending CLR Sketcher will allow you to try out some of the ways in which you can use dialogs and controls in a Windows Forms application. You will not necessarily end up with the GUI for CLR Sketcher that you would want in practice because you will inevitably duplicate some functions in a way that is not needed in the application.

## Adding a Dialog

It would be useful to add a dialog that you can use to enter pen widths, to allow elements to be drawn with lines of different thicknesses. Your first thought as to how to do this is likely to involve the Design window for the form — and indeed, for some predefined dialogs this is the place to start. However, when you want to create your own dialog from the ground up, the starting point is Solution Explorer.

To add a dialog, you actually add a form to the project that you then modify to make it a dialog window. In Solution Explorer, right-click your project, click the Add menu item, then click New Item. In the dialog that displays, select the UI group in the left pane; then select Windows Form in the right pane. Enter the name as PenDialog.cs and click the OK button. The .cs extension identifies that the dialog is for a C++/CLI program. A new Design window will display showing the dialog. In the Properties window for the dialog, change the FormBorderStyle property in the Appearance group to FixedDialog and set the ControlBox, MinimizeBox, and MaximizeBox properties in the Window Style group to false. Change the value of the Text property to Set Pen Width. You now have a modal dialog for setting the pen width, so next you can add the controls you need to the dialog.

## Customizing the Dialog

You'll use radio buttons to allow a pen width to be chosen, and place them within a group box that serves to keep them in a group in which only one radio button can be checked at one time. Drag a GroupBox control from the Containers group in the Toolbox window onto the dialog you have created. Change the value of the Text property for the group box to Select Pen Width and change the value of the (name) property to penWidthGroupBox. Adjust the size of the group box by dragging its border so that it fits nicely within the dialog frame. Drag six RadioButton controls from the Toolbox window to the group box and arrange them in a rectangular configuration as you did in the MFC Sketcher program. You'll notice that alignment guides to help you position the controls display automatically for each RadioButton control after the first. Change the text properties for the radio button controls to Pen Width 1 through Pen Width 6, and the corresponding (name) property values to penWidthButton1 through penWidthButton6. Change the value of the Checked property for penWidthButton1 to true.

Next you can add two buttons to the dialog and change their Text properties to OK and Cancel, and the (name) properties to penWidthOK and penWidthCancel. Return to the dialog's Properties window and set the AcceptButton and CancelButton property values to penWidthOK and penWidthCancel by selecting from the list in the values column. Verify that the DialogResult property values for the buttons are OK and Cancel; this will cause the appropriate DialogResult value to be returned when the dialog is closed by the user clicking one button or the other. You should now have a dialog in the Design window that looks similar to Figure 18-20.

![](img/285328c3dc38864544b261ce1963585c_1147_0.png)

FIGURE 18-20
