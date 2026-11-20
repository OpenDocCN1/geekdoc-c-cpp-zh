# Example 4-1

# Password Validation

+   1. Start a new project. The idea of this project is to ask the user to input a password. If correct, a message box appears to validate the user. If incorrect, other options are provided.

+   2. Place a two buttons, a label box, and a text box on your form so it looks something like this:

![](bbox=[0.03, 0.18, 0.4, 0.35])

+   3. Set the properties of the form and each object (we do the buttons first so their names are available for the form properties).

+   **button1:**
+   Name btnValid
+   Text &Accept

+   **button2:**
+   Name btnExit
+   Text E&xit

+   **Form1:**
+   Name frmPassword
+   AcceptButton btnValid
+   CancelButton btnExit
+   FormBorderStyle FixedSingle
+   StartPosition CenterScreen
+   Text Password Validation

+   **label1:**
+   AutoSize False
+   BorderStyle Fixed3D
+   Font Size 10
+   Font Style Bold
+   Text Please Enter Your Password:
+   TextAlign MiddleCenter