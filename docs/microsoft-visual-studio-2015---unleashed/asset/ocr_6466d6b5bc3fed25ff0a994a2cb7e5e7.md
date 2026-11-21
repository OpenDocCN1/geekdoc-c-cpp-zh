# The SplitContainer

The SplitContainer control is a much enhanced alternative to the original Splitter control that was included with .NET 1.0/1.1/Visual Studio 2003. This control represents the marriage of two panels and a splitter; the splitter separates the two panels either horizontally or vertically and enables a user to manually adjust the space (in the horizontal or vertical) that each panel consumes within the overall container.

Figure 20.13 shows the versatility of this control; two split containers, one embedded within a panel hosted by the other, are used to provide both vertical and horizontal resizing capabilities for the panels on a form. (Panel 2 isn't visible because it is the panel functioning as the container for the split container with panels 3 and 4.) By dragging the split line to the right of panel 1, you can increase or decrease the horizontal real estate it occupies on the form. The same is true for the split line between panel 3 and panel 4; dragging this adjusts the ratio of space that both panels vertically occupy in relation to one another.

![](bbox=[0.11, 0.35, 0.88, 0.54])

FIGURE 20.13 Resizing with the SplitContainer: a horizontal SplitContainer embedded in a vertical SplitContainer.

# The ToolStripContainer

Many applications support the capability to drag and dock a toolbar, menu, and the like to any side of a form: top, bottom, left, or right. Visual Studio itself is an example of just such an application. By grabbing and dragging a Visual Studio toolbar, you can reposition it, for example, to the left side of the IDE. The ToolStripContainer control enables this functionality in your applications as well; it is a combination of four panels, each positioned on the four different edges of the containing form. These panels are used to host ToolStrip controls (more on these in a bit) and (at runtime) enable users to move tool strips within and between the four panels.

> **Note**
> 
> Although the ToolStripContainer provides a convenient vehicle for snapping tool strips to the sides of a form, there is unfortunately no built-in support for “floating” tool strips.

The design experience is simple: you can shuffle controls around to the four different panels depending on where you want them positioned within the