# Figure 3-24 Handling an exception

```
private void calculateButton_Click(object sender, EventArgs e)
{
    try
    {
        double miles;    // To hold miles driven
        double gallons;  // To hold gallons used
        double mpg;      // To hold MPG

        // Get the miles driven and assign it to
        // the miles variable.
        miles = double.Parse(milesTextBox.Text);

        // Get the gallons used and assign it to
        // the gallons variable.
        gallons = double.Parse(gallonsTextBox.Text);

        // Calculate MPG.
        mpg = miles / gallons;

        // Display the MPG in the mpgLabel control.
        mpgLabel.Text = mpg.ToString();
    }
    catch
    {
        // Display an error message.
        MessageBox.Show("Invalid data was entered.");
    }
}
```

If this statement throws an exception...

The program jumps to the catch clause and executes the statements in the catch block.

wish.) Inside the catch block, we can use the name `ex` to access the exception object's properties. One of these is the Message property, which contains the exception's default error message. The following code shows how this can be done. This is another modification of the Fuel Economy project's calculateButton_Click event handler.

```
1 private void calculateButton_Click(object sender, EventArgs e)
2 {
3    try
4    {
5       double miles;    // To hold miles driven
6       double gallons;  // To hold gallons used
7       double mpg;      // To hold MPG
8
9       // Get the miles driven and assign it to
10      // the miles variable.
11      miles = double.Parse(milesTextBox.Text);
12
13      // Get the gallons used and assign it to
14      // the gallons variable.
15      gallons = double.Parse(gallonsTextBox.Text);
16
17      // Calculate MPG.
18      mpg = miles / gallons;
19
20      // Display the MPG in the mpgLabel control.
21      mpgLabel.Text = mpg.ToString();
22   }
23   catch (Exception ex)
24   {
25      // Display the default error message.
26      MessageBox.Show(ex.Message);
27   }
28 }
```