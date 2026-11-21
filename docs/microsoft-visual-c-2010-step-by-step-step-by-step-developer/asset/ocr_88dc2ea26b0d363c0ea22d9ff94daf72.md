# 6. Add the following code shown in bold type to the add_Click method:

```
private void add_Click(object sender, RoutedEventArgs e)
{
    string nameAndTower = String.Format(
        "Member name: {0} {1} from the tower at {2} rings the following methods:",
        FirstName.Text, LastName.Text, towerNames.Text);

    StringBuilder details = new StringBuilder();
    details.AppendLine(nameAndTower);

    foreach (CheckBox cb in methods.Items)
    {
        if (cb.IsChecked.Value)
        {
            details.AppendLine(cb.Content.ToString());
        }
    }

    MessageBox.Show(details.ToString(), "Member Information");
}
```

This block of code creates a string variable called nameAndTower that it fills with the name of the member and the tower to which the member belongs.

Notice how the code accesses the Text property of the text box and combo box controls to read the current values of those controls. Additionally, the code uses the static String.Format method to format the result. The String.Format method operates in a similar manner to the Console.WriteLine method, except that it returns the formatted string as its result rather than displaying it on the screen.

The code then creates a StringBuilder object called details. The method uses this StringBuilder object to build a string representation of the information it will display. The text in the nameAndTower string is used to initially populate the details object. The code then iterates through the Items collection in the methods list box. If you recall, this list box contains check box controls. Each check box is examined in turn, and if the user has selected it, the text in the Content property of the check box is appended to the details StringBuilder object. There is one small quirk here. Remember that a CheckBox can be set to true, false, or null. The IsChecked property actually returns a nullable bool? value. You access the Boolean value of the IsChecked property through the Value property.

Finally, the MessageBox class provides static methods for displaying dialog boxes on the screen. The Show method used here displays the contents of the details string in the body of the message box and will put the text "Member Information" in the title bar. Show is an overloaded method, and there are other variants that you can use to specify icons and buttons to display in the message box.