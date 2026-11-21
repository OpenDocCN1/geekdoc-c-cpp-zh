+   7. On the Debug menu, click Start Without Debugging. When the form runs, it should look like the following image:

![](bbox=[0.2, 0.13, 0.71, 0.45])

Notice that the methods list box is currently empty. You will add code to populate it in a later exercise.

+   8. Click the drop-down arrow in the Tower combo box. The list of towers is currently empty. Again, you will write code to fill this combo box in a later exercise.

+   9. Close the form, and return to Visual Studio 2010.

# Changing Properties Dynamically

You have been using the Design View window, Properties window, and XAML pane to set properties statically. When the form runs, it would be useful to reset the value of each control to an initial default value. To do this, you will need to write some code (at last). In the following exercises, you will create a private method called Reset. Later, you will invoke the Reset method when the form first starts as well as when the user clicks the Clear button.

> Create the Reset method

+   1. In the Design View window, right-click the form, and then click View Code. The Code and Text Editor window opens and displays the MainWindow.xaml.cs file so that you can add C# code to the form.