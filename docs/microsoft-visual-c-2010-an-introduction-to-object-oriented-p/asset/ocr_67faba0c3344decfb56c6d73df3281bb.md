![](bbox=[0.24, 0.05, 0.88, 0.42])

Figure 3-17 Displaying the error list at the bottom of the screen

As with console-based programs, GUI applications might compile successfully but contain logical errors. For example, you might type a minus sign instead of a plus sign in the statement that calculates the sum of the two input numbers. You should be prepared to execute a program multiple times and carefully examine the output to discover any logical errors.

# Deleting an Unwanted Event-Handling Method

When you are working in the Form Designer in the IDE, it is easy to inadvertently double-click a control and automatically create an event-handling method that you do not want. For example, you might double-click a Label named labe11 by mistake and generate a method named labe11_Click(). You can leave the automatically created method empty so that no actions result, but in a professional program you typically would not include empty methods. You cannot just delete the method because, behind the scenes, other code will have been created that refers to the method, and the program will not compile. Instead of deleting the method code, you should click the control with the unwanted method so it appears in the Properties window, then click the Events button, which looks like a lightning bolt. Select the event you want to eliminate, and delete the name of the method (see Figure 3-18). This eliminates all the references to the method, and your program can again run successfully.