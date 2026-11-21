# Perspective

In this chapter, you learned how to use five new controls for building Windows Forms applications. These controls are the ones you'll use most often. If you need to use any of the controls that weren't presented here, though, you should be able to figure out how to do that on your own. In most cases, it's just a matter of becoming familiar with the properties, methods, and events that are available, and you can usually do that by reviewing the documentation for the control and the class it's based on.

In addition, you learned how to work with a project that contains two or more forms. Specifically, you learned how to work with projects that use dialog boxes.

For many projects, the skills presented in this chapter are the only ones you'll need when you're working with the forms of an application. In chapter 12, though, you'll learn another technique for passing data between forms.

# Terms

+   combo box
+   list box
+   radio button
+   group box
+   check box
+   tab order
+   modal form
+   modeless form

# Exercise 10-1 Create the Customer Payment application

This exercise will guide you through the process of creating the Customer Payment application that's described in this chapter. To make that easier for you, you'll start from an application that contains the Customer form.

# Open the project and prepare the two forms

+   1. Open the application that's in the C:\C++ 2008\Chapter 10\CustomerPayment directory. This application contains a single form named Form1.
+   2. Rename Form1 to frmCustomer as explained in figure 10-9. Make sure to change the file name and any references to that name throughout the project.
+   3. Add a second form named frmPayment to the project, and add an #include directive for this form to the main source file as shown in figure 10-10.