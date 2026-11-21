+   3. Display the code for MainPage.xaml.cs in the Code and Text Editor window and locate the showStepsClick method.
+   
+   This method runs when the user selects the Show Steps button on the form. Currently, the method is empty.

+   4. Add the following statements shown in bold to the showStepsClick method:

```
private void showStepsClick(object sender, RoutedEventArgs e)
{
    int amount = int.Parse(number.Text);
    steps.Text = "";
    string current = "";
}
```

The first statement converts the string value in the Text property of the number box into an int by using the Parse method of the int type and stores it in a local variable called amount.

The second statement clears the text displayed in the lower box by setting its Text property to the empty string.

The third statement declares a string variable called current and initializes it to the empty string. You'll use this string to store the digits generated at each iteration of the loop that's used to convert the decimal number to its octal representation.

+   5. Add the following do statement (shown in bold) to the showStepsClick method:

```
private void showStepsClick(object sender, RoutedEventArgs e)
{
    int amount = int.Parse(number.Text);
    steps.Text = "";
    string current = "";

    do
    {
        int nextDigit = amount % 8;
        amount /= 8;
        int digitCode = '0' + nextDigit;
        char digit = Convert.ToChar(digitCode);
        current = digit + current;
        steps.Text += current + "\n";
    }
    while (amount != 0);
}
```

The algorithm used here repeatedly performs integer arithmetic to divide the amount variable by 8 and determine the remainder. The remainder after each successive division constitutes the next digit in the string being built. Eventually, when amount is reduced to 0, the loop finishes.

Notice that the body must run at least once. This behavior is exactly what is required because even the number 0 has one octal digit.

Look more closely at the code; you'll see that the first statement executed by the do loop is this:

```
int nextDigit = amount % 8;
```