Right-click the new line button and display its properties. In the Properties window, change the value of the (Name) property in the Design group to toolStripLineButton. You can also change the value of the ToolTipText property to something helpful, such as Draw lines.

The DisplayStyle property determines how the button is displayed on the toolbar. The default value is Image, which causes just the bitmap image to be displayed. You could change this to Text, which causes the value of the Text property to be displayed with no image. We need something short and meaningful for the value of the Text property, so I chose just the name of the shape, such as Circles for the button to draw circles. Setting the value of DisplayStyle to ImageAndText results in the image and the value of the Text property being displayed.

To be consistent with the standard buttons, you really want the new button to be transparent. To arrange this, set the ImageTransparentColor property value for each of the buttons to White.

Select the Events button to display the events for the button. You don't want to create a new handler for this button as the handler for the Line menu item will work perfectly well. Click the down arrow in the value column for the Click event for the button to display the available handler functions, as shown in Figure 15-24.

![](bbox=[0.54, 0.25, 0.89, 0.5])

# FIGURE 15-24

Select the lineToolStripMenuItem_Click handler from the list to register this function as the delegate for the Click event for the button. Repeat this process to create buttons to create the element toolbar buttons for drawing rectangles, circles, and curves, and, in each case, set the Click event handler to be the corresponding menu item Click event handler.

Before you add the buttons for element colors, click the down arrow at the side of the Add ToolStripButton icon on the toolbar and select Separator from the list; this inserts a separator to divide the element type button group from the colors group. You can now add the four buttons for colors, with the Click event handler being the same as the handler for the corresponding menu item. Don't forget to set the button properties in the same way as for the element type buttons.

The toolbar buttons don't get updated when you change the element type or drawing color, so you need to add some code for this. You can add two private functions to the Form1 class, one to update the state of the element buttons and the other to update the state of the color buttons. You can add these by right-clicking Form1 in Class View and selecting Add > Add Function... from the pop-up. Here's the code for the first function:

```
```
// Set the state of the element type toolbar buttons
void SetElementTypeButtonsState(void)
{
toolStripLineButton->Checked = elementType == ElementType::LINE;
toolStripRectangleButton->Checked = elementType == ElementType::RECTANGLE;
```
```