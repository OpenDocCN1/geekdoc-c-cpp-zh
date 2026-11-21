perspective and enabling you to share the control among multiple projects. For production scenarios, this is clearly the best route. However, for simple prototyping work, as you are doing here with the CSR form application, the ease and simplicity of just adding a new class to the existing project make this approach preferable to using the separate project approach. The class lives inside the same namespace as the form class.

If you were ever in a position to transition from prototyping to actual production development, nothing would preclude you from refactoring the control by simply copying the user control class file and embedding it in a separate control library project.

As soon as you add the user control class to the project, you are presented with the User Control Designer. The designer works the same way as the Windows Forms Designer; to build the user control, you drag components or controls from the Toolbox onto its surface.

# Adding Controls

Obviously, the controls that you use to build your composite control entirely depend on how you envision the control's functionality. As an example, to create an order display control, you need to think about the underlying data structure of an order. An order record might contain the following:

+   - An order number
+   - A series of dates that capture the date the order was placed, the date the order was shipped, and so on
+   - A list of items included on the order
+   - The billing information and shipping address
+   - Miscellaneous comments

Because this is a lot of information to try to cram onto one screen, you can turn to the TabControl. A tab control is another general-purpose container control that enables you to organize content across several pages that are accessed via tabs. Within each tab, you can leverage the TableLayoutPanel and implement most of the order fields with simple label and text box pairs.

As mentioned earlier, the whole process of getting these controls into the user control works identically to the Windows Forms Designer: You drag and drop the controls from the Toolbox onto the user control design surface. Figure 20.31 shows the OrderDisplay user control with its user interface completed.