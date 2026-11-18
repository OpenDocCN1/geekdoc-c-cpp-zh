| Android | 2.1+ |
|---|---|
| Chrome | 10.0+ |
| Firefox | 3.6+ |
| Internet Explorer | 6.0+ |
| iOS Safari | - |
| Opera | - |
| Safari | 3.2+ |

# BEGINNER RECIPE: Dragging and Dropping Across divs

This recipe will use the drag-and-drop functionality to allow the user to drag a note image to a corkboard dropzone. When the drop of the note occurs, a new copy of the note image selected will be added to the corkboard, as shown in Figure 13.1.

This recipe will show you the basics of creating a drag-and-drop use case by using the attributes of draggable and droppable along with the key events and DataTransfer interface. Listing 13.1 shows the code for this example, but you can follow these steps to create the file:

+   1. Create a blank HTML page with the style and body sections shown in Listing 13.1. In the body section, make sure to add the event handler attributes to the note images and the board div.
+   2. Add the fileAttributes section to the HTML body where the recipe will display the file attributes.

![](bbox=[0.27, 0.7, 0.63, 0.86])

Figure 13.1 Sample output showing basic drag-and-drop functionality using draggable notes on the left and a drop zone on the right