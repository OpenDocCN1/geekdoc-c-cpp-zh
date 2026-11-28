```
{
    // Deposit the amount into the account.
    account.Deposit(amount);

    // Display the new balance.
    balanceLabel.Text = account.Balance.ToString("c");

    // Clear the text box.
    depositTextBox.Clear();
}
else
{
    // Display an error message.
    MessageBox.Show("Invalid amount");
}
}

private void withdrawButton_Click(object sender, EventArgs e)
{
    decimal amount; // To hold the amount of withdrawal

    // Convert the amount to a decimal.
    if (decimal.TryParse(withdrawTextBox.Text, out amount))
    {
        // Withdraw the amount from the account.
        account.Withdraw(amount);

        // Display the new balance.
        balanceLabel.Text = account.Balance.ToString("c");

        // Clear the text box.
        withdrawTextBox.Clear();
    }
    else
    {
        // Display an error message.
        MessageBox.Show("Invalid amount");
    }
}

private void exitButton_Click(object sender, EventArgs e)
{
    // Close the form.
    this.Close();
}
}
```

# Overloaded Methods

Sometimes you need different ways to perform the same operation. For example, the BankAccount class that you wrote in Tutorial 9-3 has a Deposit method that accepts a decimal argument. Suppose you are using the class in an application that needs to pass a double variable to the method instead of a decimal variable. In this application, before you call the Deposit method, you have to convert the double variable to a decimal so it can be passed to the method. It would be nice if the Deposit method could accept either a decimal argument or a double argument. Then, it would be unnecessary to convert a double variable before passing it to the method. This can be accomplished with overloading.