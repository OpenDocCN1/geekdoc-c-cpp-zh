5. Scroll up and add the following using directive shown in bold to the list at the top of the file (the ellipsis character [...] indicates statements that have been omitted for brevity):

using System;
...
using Windows.UI.Xaml.Navigation;
using Windows.UI.Popups;

6. Return to the okClick method and add the code shown here in bold:

private void okClick(object sender, RoutedEventArgs e)
{
    MessageDialog msg = new MessageDialog("Hello <userName.Text>");
    _ = msg.ShowAsync(); // Display the message box, but ignore the value returned
}

This code will run when the user selects the OK button. Again, don't worry too much about the syntax. Just be sure you copy the code exactly as shown, you'll find out what these statements mean in the next few chapters. The key things to understand are that the first statement creates a MessageDialog object with the message "Hello <YourName>" where <YourName> is the name that you type into the TextBox control on the form. The second statement displays the MessageDialog, causing it to appear on the screen. The MessageDialog class is defined in the Windows.UI.Popups namespace, which is why you added it in step 5.

**Note** The ShowAsync() method returns a value, but in this example, you aren't interested in what this value is. You simply want to use the method to display the message. In cases such as this, the syntax \_ = indicates that the value should be discarded. If you omit these two characters, the code will still work, but Visual Studio will display a warning. Visual Studio does this by adding a wavy green line under the entire statement. If you hover over this line of code, Visual Studio displays a warning message that states, "Because this call is not awaited, execution of the current method continues before the call is completed. Consider applying the 'await' operator to the result of the call. Expression value is never used." Essentially, this alerts you to the fact that your call is ignored the return value, but you might not be aware of this. In cases such as this, it's always better to be explicit and highlight that you're intentionally ignoring the return value. This syntax is called a discard.

7. Select the MainPage.xaml tab above the Code and Text Editor window to display the form in the Design View window again.

8. In the lower pane displaying the XAML description of the form, examine the Button element, but be careful not to change anything. Notice that it now contains an attribute named C1ick that refers to the okClick method.

<Button x:Name="ok" ... Click="okClick" />

9. On the Debug menu, select Start Debugging.