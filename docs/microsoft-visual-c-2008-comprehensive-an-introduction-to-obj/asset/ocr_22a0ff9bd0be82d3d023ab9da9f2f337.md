# CREATING A FILE IN A GUI ENVIRONMENT

The file writing and reading examples in this chapter have used console applications so that you could concentrate on the features of files in the simplest environment. However, you can write and read files in GUI environments as well. In the next steps, you will create two applications. The first allows a user to enter invoice records using a Form and to store them in a file. The second application allows a user to view stored records using a Form.

To write a GUI application that creates a file:

+   1. Open the Visual Studio IDE and start a new Windows Forms Application project named EnterInvoices.

+   2. Create a Form like the one shown in Figure 13-25 by making the following changes:
+   » Change the Text property of the Form to Invoice Data.
+   » Drag a Label onto the Form and change its Text property to Enter invoice data. Increase the Label's Font to 12.
+   » Drag three more Labels onto the Form and change their Text properties to Invoice number, Last name, and Amount, respectively.
+   » Drag three TextBoxes onto the Form next to the three descriptive Labels. Change the Name properties of the three TextBoxes to invoiceBox, nameBox, and amountBox, respectively.
+   » Drag a Button onto the Form, change its Name to enterButton, and change its Text to Enter record. If necessary, resize enterButton so that all of its text is visible.

![](bbox=[0.613, 0.328, 0.963, 0.613])

+   3. View the code for the Form. At the start of the class, before the Form1() constructor, add the shaded code shown in Figure 13-26. The new code contains statements that perform the following:
+   » Declare a delimiter that will be used to separate records in the output file.
+   » Declare a path and filename. You can change the path if you want to store the file in a different location on your system.
+   » Declare variables for the number, name, and amount of each invoice.
+   » Open the file and associate it with a StreamWriter.