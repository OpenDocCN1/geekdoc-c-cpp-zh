# # How to display a dialog box

One way an application can communicate with its users is by displaying a dialog box that contains a message. In this chapter, dialog boxes are used to display messages about exceptions that have occurred. Keep in mind, however, that dialog boxes can also be used for many other purposes.

To display a simple dialog box, you use the Show method of the MessageBox class as shown in figure 7-2. The syntax shown here lets you display a dialog box that contains a message, a title, and an OK button. For now, this simple dialog box is adequate.

In Chapter 10, however, you’ll learn how to use the MessageBox class to display more complex dialog boxes that include Yes, No, Cancel, Abort, Retry, and Ignore buttons, and you’ll learn how to write code that checks which button the user selected. That way, you can handle an exception differently depending on how the user responds to the dialog box.