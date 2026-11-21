
## The Invoice Total form

![](img/02fb839fef7d0d6dbcc9389ed7c298da_148_0.png)

## The controls that are referred to in the code

| Object type | Name | Description |
|---|---|---|
| TextBox | txtSubtotal | A text box that accepts a subtotal amount |
| TextBox | txtDiscountPercent | A read-only text box that displays the discount percent |
| TextBox | txtDiscountAmount | A read-only text box that displays the discount amount |
| TextBox | txtTotal | A read-only text box that displays the invoice total |
| Button | btnCalculate | Calculates the discount amount and invoice total when clicked |
| Button | btnExit | Closes the form when clicked |

## The event handlers for the Invoice Total form

```csharp
private void btnCalculate_Click(object sender, System.EventArgs e)
{
    decimal subtotal = Convert.ToDecimal(txtSubtotal.Text);
    decimal discountPercent = .25m;
    decimal discountAmount = subtotal * discountPercent;
    decimal invoiceTotal = subtotal - discountAmount;

    txtDiscountPercent.Text = discountPercent.ToString("p1");
    txtDiscountAmount.Text = discountAmount.ToString("c");
    txtTotal.Text = invoiceTotal.ToString("c");

    txtSubtotal.Focus();
}

private void btnExit_Click(object sender, System.EventArgs e)
{
    this.Close();
}
```

## The enhanced Invoice Total application

Figure 4-17 presents an enhanced version of the Invoice Total application that illustrates some of the other skills presented in this chapter. On the left side of the form, a new label and text box have been added below the Enter Subtotal text box. These controls display the last subtotal that the user has entered. On the right side of the form, three pairs of labels and text boxes are used to display the number of invoices that have been entered, a total of the invoice totals, and the invoice average. The form also has a Clear Totals button that clears the totals on the right side of the form so the user can enter another batch of invoices.

The controls that have been added to this form are named with our standard naming conventions, which are based on the names that are used to identify text boxes and labels. In this case, txtEnterSubtotal is used for the text box that lets the user enter a subtotal, txtSubtotal is used for the text box that displays the last subtotal that the user has entered, txtNumberOfInvoices is used for the text box that displays the number of invoices, txtTotalOfInvoices is used for the text box that displays the total of the invoice totals, txtInvoiceAverage is used for the text box that displays the invoice average, and btnClearTotals is used for the Clear Totals button.

In the code for this form, the enhancements are shaded so they’re easy to review. This code starts with the declarations of the three class variables: numberOfInvoices, totalOfInvoices, and invoiceAverage. These are the variables whose values need to be retained from one execution of an event handler to another. They are initialized with zero values.

In the event handler for the Click event of the Calculate button, the second shaded line adds rounding to the calculation for the discount amount. That’s necessary so only the exact amount of the invoice is added to the total for the invoices. Otherwise, the total for the invoices may become incorrect. Then, the next shaded statement displays the subtotal entered by the user in the Subtotal text box. That way, all of the data for the last invoice is shown in the text boxes on the left side of the form while the user enters the subtotal for the next invoice.

The next set of shaded statements shows how the class variables are used after each subtotal entry has been processed. The first three statements add 1 to the number of invoices, add the invoice total to the total of invoices, and calculate the invoice average. Then, the next three shaded lines assign the new values of the class variables to the text boxes that will display them. The last shaded line in this event handler assigns an empty string to the subtotal text box so the user can enter the subtotal for the next invoice.

In the event handler for the Click event of the Clear Totals button, the first three statements reset the class variables to zeros so the user can enter the subtotals for another batch of invoices. Then, the next three statements set the text boxes that display these variables to empty strings. The last statement moves the focus to the Enter Subtotal text box so the user can start the first entry of another batch of invoices.

## The enhanced Invoice Total form

![](img/02fb839fef7d0d6dbcc9389ed7c298da_150_0.png)

## The code for the class variables and two event handlers

```csharp
int numberOfInvoices = 0;
decimal totalOfInvoices = 0m;
decimal invoiceAverage = 0m;

private void btnCalculate_Click(object sender, EventArgs e)
{
    decimal subtotal = Convert.ToDecimal(txtEnterSubtotal.Text);
    decimal discountPercent = .25m;
    decimal discountAmount = Math.Round(subtotal * discountPercent, 2);
    decimal invoiceTotal = subtotal - discountAmount;

    txtSubtotal.Text = subtotal.ToString("c");
    txtDiscountPercent.Text = discountPercent.ToString("p1");
    txtDiscountAmount.Text = discountAmount.ToString("c");
    txtTotal.Text = invoiceTotal.ToString("c");

    numberOfInvoices++;
    totalOfInvoices += invoiceTotal;
    invoiceAverage = totalOfInvoices / numberOfInvoices;

    txtNumberOfInvoices.Text = numberOfInvoices.ToString();
    txtTotalOfInvoices.Text = totalOfInvoices.ToString("c");
    txtInvoiceAverage.Text = invoiceAverage.ToString("c");

    txtEnterSubtotal.Text = "";
    txtEnterSubtotal.Focus();
}

private void btnClearTotals_Click(object sender, System.EventArgs e)
{
    numberOfInvoices = 0;
    totalOfInvoices = 0m;
    invoiceAverage = 0m;

    txtNumberOfInvoices.Text = "";
    txtTotalOfInvoices.Text = "";
    txtInvoiceAverage.Text = "";

    txtEnterSubtotal.Focus();
}
```

Figure 4-17 The enhanced Invoice Total application

## Perspective

If you understand the code in the enhanced Invoice Total application, you’ve come a long way. If not, you should get a better understanding for how this application works when you do the exercises for this chapter. Once you understand it, you’ll be ready to learn how to code selection and iteration statements so you can add logical operations to your applications.

## Terms

| Term | Term |
| --- | --- |
| built-in data type | widening conversion |
| bit | explicit cast |
| byte | narrowing conversion |
| integer | strict type semantics |
| Unicode character set | static method |
| ASCII character set | argument |
| Boolean value | precision |
| variable | banker’s rounding |
| constant | string |
| declare | string literal |
| initialize | null value |
| camel notation | empty string |
| Pascal notation | concatenate |
| literal | append |
| scientific notation | escape sequence |
| arithmetic expression | verbatim string literal |
| arithmetic operator | structure |
| operand | value type |
| binary operator | reference type |
| unary operator | scope |
| prefix an operand | class scope |
| postfix an operand | class variable |
| assignment statement | method scope |
| assignment operator | lifetime |
| order of precedence | enumeration |
| casting | member |
| implicit cast | nullable type |

## Exercise 4-1 Modify the Invoice Total application

In this exercise, you'll modify the Invoice Total application that's presented in this chapter.

## Open the Invoice Total application

- 1. Open the application that's in the C:\C# 2012\Chapter 04\InvoiceTotal directory. This is the application that's presented in figure 4-16.

## Test the code for the Invoice Total application

- 2. Build and run the application, and enter a valid subtotal to verify that the correct discount is being taken. Then, enter a valid subtotal like 225.50 that will yield a discount amount that has more than two decimal places, and make sure that only two decimal places are displayed for the discount amount and total.

- 3. Enter "$1000" for the subtotal and click the Calculate button. This time, an exception should occur, Visual Studio should enter break mode, and the Exception Assistant should display a message that indicates that the input string was not in a correct format.

- 4. Note the highlighted statement. This shows that the assignment statement can't convert the string that was entered to the decimal data type. Next, move the mouse pointer over txtSubtotal.Text so you can see the data tip that shows that the current value is $1000. Then, click the Stop Debugging button in the Debug toolbar to end the application.

## Experiment with the code

- 5. Modify the first statement in the btnCalculate_Click method so it uses the Parse method of the Decimal class instead of the ToDecimal method of the Convert class. Then, test the application to verify that it still works the same.

- 6. Round the values that are stored in the discountAmount and invoiceTotal variables to two decimal places, and delete the formatting codes for the statements that convert these variables to strings. Then, test the application to make sure that only two decimal places are displayed for the discount amount and total.

## Save and close the project

- 7. Save the solution and close it.
