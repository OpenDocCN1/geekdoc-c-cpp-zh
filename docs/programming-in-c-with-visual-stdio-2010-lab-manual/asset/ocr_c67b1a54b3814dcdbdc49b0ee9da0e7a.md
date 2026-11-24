double. Store the double value in a variable called numberDouble. Use the TryParse method of the double type to perform the conversion. If the text that the user enters is not valid, display a message box with the text "Please enter a double," and then execute a return statement to quit the method:

Note: You can display a message in a message box by using the MessageBox.Show method.

+   Add the code in the following code example to the calculateButton_Click method.

```
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    // Get a double from the TextBox
    double numberDouble;
    if (!double.TryParse(inputTextBox.Text, out numberDouble))
    {
        MessageBox.Show("Please enter a double");
        return;
    }
}
```

+   3. Check that the value that the user enters is a positive number. If it is not, display a message box with the text "Please enter a positive number," and then return from the method:

+   Add the statements in the following code example to the calculateButton_Click method, after the code that you added in the previous step.

```
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Check that the user has entered a positive number
    if (numberDouble <= 0)
    {
        MessageBox.Show("Please enter a positive number");
        return;
    }
}
```

+   4. Calculate the square root of the value in the numberDouble variable by using the Math.Sqrt method. Store the result in a double variable called squareRoot