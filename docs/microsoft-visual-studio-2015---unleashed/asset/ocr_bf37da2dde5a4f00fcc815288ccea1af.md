parent form. Figure 20.14 shows a ToolStripContainer in design mode. The smart tag offers up control over the visibility of the top, left, right, and bottom panels. Each panel is hidden by default. You can click any of the arrows on the sides of the container to expand the corresponding panel and give you room to place tool strips within the panel.

![](bbox=[0.22, 0.16, 0.77, 0.38])

Although it is convenient to be able to place items in a ToolStripContainer within the designer, the real benefit that you get from the control is the automatic support for dragging and dropping between panels at runtime. This means that, without writing a single line of layout or positioning code, you have enabled functionality that lets users place their menus or toolbars wherever they want within the form. Figure 20.15 shows a toolbar, hosted in a ToolStripContainer, which has been redocked from the top panel to the left panel at runtime.

![](bbox=[0.3, 0.55, 0.68, 0.77])

Multiple ToolStrip controls can also be stacked within any of the given panels in the ToolStripContainer. Figure 20.16 shows multiple command bars stacked within the rightmost panel. As noted later in the chapter, a control's z-order dictates its place within the stack.