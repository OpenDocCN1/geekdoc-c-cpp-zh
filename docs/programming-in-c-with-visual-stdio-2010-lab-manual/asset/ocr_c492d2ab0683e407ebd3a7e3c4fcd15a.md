The MainWindow window should look like the following screen shot.

![](bbox=[0.22, 0.15, 0.83, 0.48])

# Task 3: Add code to generate the binary representation of an integer value

+   1. Create an event handler for the Click event of the button:
+      a. In the MainWindow window, click the Button control.
+      b. In the Properties window, click the Events tab.
+      c. In the list of events, double-click the Click event.
+   
+   2. In the convertButton_Click method, add code to read the data that the user enters in the inputTextBox TextBox control, and then convert it into an int type. Store the input value in a variable called i. Use the TryParse method of the int type to perform the conversion. If the text that the user enters is not valid, display a message box with the text "TextBox does not contain an integer." and then execute a return statement to quit the method:
+      * Add the code in the following code example to the convertButton_Click method.