# Using the Toolbox to Add a Button to a Form

+   1. When a user clicks a Button, the action fires a click event that causes the Button's Click() method to execute.
+   2. If a Button's identifier is reportButton, then the name of its Click() method is reportButton.Click().
+   3. You can write any statements you want between the curly braces of a Button's Click() method.

The false statement is #2. If a Button's identifier is reportButton, then the name of its Click() method is reportButton.Click().

# Adding Labels and TextBoxes to a Form

Suppose you want to create an interactive GUI program that accepts two numbers from a user and outputs their sum when the user clicks a Button. To provide prompts for the user and to display output, you will need to add Labels to a Form, and to get input from a user, you will need to provide TextBoxes.

Labels are controls that you use to display text to communicate with an application's user. Just like a Button, you can drag a Label onto a Form, as shown in Figure 3-7. By default, the first Label you drag onto a Form is named Label1. You can change its Text property to display any string of text; depending on the amount of text you enter, you might need to change the size of the Label by dragging its resizing handles or altering its Size property. If you want to create multiple lines of text on a Label, use the arrow to the right of the Text property to open an editor and type the needed text in separate lines. In Figure 3-7, “Enter a number” has been assigned to Label1's Text property.