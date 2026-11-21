Note The XAML description of the form in the lower pane now includes the label control, together with properties such as its location on the form, governed by the Margin property. The Margin property consists of four numbers indicating the distance of each edge of the label from the edges of the form. If you move the control around the form, the value of the Margin property changes. If the form is resized, the controls anchored to the form's edges that move are resized to preserve their margin values. You can prevent this by setting the Margin values to zero. You learn more about the Margin and also the Height and Width properties of WPF controls in Chapter 22, “Introducing Windows Presentation Foundation.”

+   4. On the View menu, click Properties Window.
+   
+   If it was not already displayed, the Properties window appears on the lower right side of the screen, under Solution Explorer. You can specify the properties of controls by using the XAML pane under the Design View window. However, the Properties window provides a more convenient way for you to modify the properties for items on a form, as well as other items in a project. It is context sensitive in that it displays the properties for the currently selected item. If you click the title bar of the form displayed in the Design View window, you can see that the Properties window displays the properties for the form itself. If you click the label control, the window displays the properties for the label instead. If you click anywhere else on the form, the Properties window displays the properties for a mysterious item called a grid. A grid acts as a container for items on a WPF form, and you can use the grid, among other things, to indicate how items on the form should be aligned and grouped together.

+   5. Click the label control on the form. In the Properties window, locate the FontSize property. Change the FontSize property to 20, and then in the Design View window click the title bar of the form.
+   
+   The size of the text in the label changes.

+   6. In the XAML pane below the Design View window, examine the text that defines the label control. If you scroll to the end of the line, you should see the text FontSize="20". Any changes that you make by using the Properties window are automatically reflected in the XAML definitions and vice versa.
+   
+   Overtype the value of the FontSize property in the XAML pane, and change it back to 12. The size of the text in the label in the Design View window changes back.

+   7. In the XAML pane, examine the other properties of the label control.
+   
+   The properties that are listed in the XAML pane are only the ones that do not have default values. If you modify any property values by using the Properties Window, they appear as part of the label definition in the XAML pane.

+   8. Change the value of the Content property from Label to Please enter your name.
+   
+   Notice that the text displayed in the label on the form changes, although the label is too small to display it correctly.