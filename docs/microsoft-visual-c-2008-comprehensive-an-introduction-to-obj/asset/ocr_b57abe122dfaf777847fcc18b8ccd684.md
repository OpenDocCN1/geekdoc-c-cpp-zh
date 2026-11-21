7. Dismiss the MessageBox and click the other Button. Again, the correct price is displayed. Figure 10-42 shows the result when the user clicks Sausage.

![](bbox=[0.51, 0.11, 0.69, 0.25])

Figure 10-42 A MessageBox displayed by the WindowWithTwoButtons project

8. Dismiss the MessageBox and close the Form.

9. If you want, you can experiment with the Size and Location properties of the Buttons. For example, when you dragged them onto the Form, you might not have created the Button objects to be exactly the same size or distance from the top of the Form. Correct this in the Properties window if necessary. Remember to save the project after you make any changes you want to keep.

10. Close Visual Studio.

# CHAPTER SUMMARY

+   » A MessageBox is a GUI object that can contain text, buttons, and icons that inform and instruct a user. You use the static class method Show () to display a MessageBox; the method can accept strings as text or as a title for the MessageBox, and it can also accept arguments for buttons, icons, and other options.

+   » Usually you want to determine users' interactions with a MessageBox's buttons and take appropriate action based on the users' choices. DialogResult is an enumeration, or list of values, that correspond to a user's potential MessageBox button selections.

+   » Forms provide an interface for collecting, displaying, and delivering information; they are key components of GUI programs. Forms often contain controls such as text fields, buttons, and check boxes that users can manipulate to interact with a program. You can change the appearance, size, color, and window management features of a Form by setting its properties.

+   » You can create a child class from Form that becomes the main window of an application. You must derive a new custom class from the base class System.Windows.Forms.Form and write a Main () method that calls the Application.Run () method, passing an instance of your newly created Form class as an argument. This activity starts the program and makes the form visible.

+   » A window is more flexible than a MessageBox because you can place manipulatable Window controls wherever you like on the surface of the window. For example, you can create Button objects.

+   » The Visual Studio IDE provides a wealth of tools to help you design Forms. It allows you to use a visual environment rather than having to write multiple assignment statements and guess at appropriate component locations.