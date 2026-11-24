```
private void convertButton_Click(object sender, RoutedEventArgs e)
{
    // Get the integer entered by the user
    int i;
    if (!int.TryParse(inputTextBox.Text, out i))
    {
        MessageBox.Show("TextBox does not contain an integer");
        return;
    }
}
```

+   3. Check that the value that the user enters is not a negative number (the integer-to-binary conversion algorithm does not work for negative numbers). If it is negative, display a message box with the text “Please enter a positive number or zero,” and then return from the method:
+   
+   • Add the statements in the following code example to the convertButton_Click method, after the code that you added in the previous step.

```
private void convertButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Check that the user has not entered a negative number
    if (i < 0)
    {
        MessageBox.Show("Please enter a positive number or zero");
        return;
    }
}
```

+   4. Declare an integer variable called remainder and initialize it to zero. You will use this variable to hold the remainder after dividing i by 2 during each iteration of the algorithm.
+   
+   Your code should resemble the following code example.

```
private void convertButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Remainder will hold the remainder after dividing i by 2
    // after each iteration of the algorithm
    int remainder = 0;
}
```

+   5. Declare a StringBuilder variable called binary and instantiate it. You will use this variable to construct the string of bits that represent i as a binary value.