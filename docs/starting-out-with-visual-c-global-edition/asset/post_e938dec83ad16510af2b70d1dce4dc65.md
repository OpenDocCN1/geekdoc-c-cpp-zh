
## Figure 3-23 Exception reported

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_177_0.png)

The exception window that is shown in Figure 3-23 displays a lot of information, but if you look at the line just below the window's title bar, you see the message Input string was not in a correct format. That is a description of what happened to cause the exception. To get out of break mode, click a Stop Debugging button (■), or press Ctrl+Alt+Break. Visual Studio then returns to its normal mode.

## Handling Exceptions

C#, like most modern programming languages, allows you to write code that responds to exceptions when they are thrown and prevents the program from abruptly crashing. Such code is called an exception handler, and is written with the try-catch statement. There are several ways to write a try-catch statement, but the following general format is the simplest variation:

```csharp
try
{
    statement;
    statement;
    etc.
}
catch
{
    statement;
    statement;
    etc.
}
```

First the keyword try appears, followed by a group of one or more statements that appears inside a set of braces. This group of statements is known as a try block. One or more of the statements inside the try block can potentially throw an exception.

After the try block, a catch clause appears. The catch clause is followed by a group of one or more statements enclosed inside a set of braces. This group of statements is known as a catch block.

When a try-catch statement executes, the statements in the try block are executed in the order that they appear. If a statement in the try block throws an exception, the program immediately jumps to the catch clause and executes the statements in the catch block. If all the statements in the try block execute with no exception, the catch block is skipped.

Let's see how a try-catch statement can be used in the Fuel Economy application. Here is a modified version of the application's calculateButton_Click event handler:

```csharp
private void calculateButton_Click(object sender, EventArgs e)
{
   try
   {
      double miles; // To hold miles driven
      double gallons; // To hold gallons used
      double mpg; // To hold MPG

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

When you write a try-catch statement, you put all the code that might throw an exception inside the try block. In this version of the event handler, the try block appears in lines 5-21. (In this example, we have put all the statements that previously appeared in the event handler inside the try block.) If any statement inside the try block throws an exception, the program will immediately jump to the catch clause in line 23. Then, the statements in the catch block (lines 25-26) will execute.

Let's say that the application is running and the user enters invalid input into the milesTextBox control. When the event handler executes, the statement in line 11 throws an exception because the double.Parse method is not able to convert the control's Text property to a double. The program will immediately jump to the catch clause in line 23 and then execute the statements inside the catch block. Line 26 displays a message box with an error message. Figure 3-24 illustrates this process.

On the other hand, if all the statements inside the try block execute and no exceptions are thrown, the catch block will be skipped.

## Displaying an Exception's Default Error Message

When an exception is thrown, an object known as an exception object is created in memory. The exception object has various properties that contain data about the exception. When you write a catch clause, you can optionally assign a name to the exception object, as shown here:

```csharp
catch (Exception ex)
```

The expression that appears inside the parentheses specifies that we are assigning the name ex to the exception object. (There is nothing special about the name ex. That is simply the name that we've chosen for the examples. You can use any name that you wish.) Inside the catch block, we can use the name `ex` to access the exception object's properties. One of these is the Message property, which contains the exception's default error message. The following code shows how this can be done. This is another modification of the Fuel Economy project's calculateButton_Click event handler.

### Figure 3-24 Handling an exception

```csharp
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

```csharp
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

The statement in line 26 simply passes the exception object's Message property to the MessageBox.Show method. This causes the default error message to be displayed in a message box. Figure 3-25 shows an example of the message that is displayed as a result of the user entering invalid input for either the milesTextBox or the gallonsTextBox controls.

### Figure 3-25 A message box showing an exception's default error message

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_180_0.png)

In Tutorial 3-4, you create an application that uses a try-catch statement to handle exceptions that are thrown when the user enters invalid data into a TextBox control.

## Tutorial 3-4: Creating the Test Average Application with Exception Handling

- VideoNote Tutorial 3-4: Creating the Test Average Application with Exception Handling

Determining the average of a group of values is a simple calculation: You add all the values and then divide the sum by the number of values. Although this is a straightforward calculation, it is easy to make a mistake when writing a program that calculates an average. For example, let's assume that the variables a, b, and c each hold a value and we want to calculate the average of those values. If we are careless, we might write a statement such as the following to perform the calculation:

```
average = a + b + c / 3.0;
```

Can you see the error in this statement? When it executes, the division will take place first. The value in c will be divided by 3, and then the result will be added to a + b. That is not the correct way to calculate an average. To correct this error we need to put parentheses around a + b + c, as shown here:

```
average = (a + b + c) / 3.0;
```

In this tutorial, you will create an application that calculates the average of three test scores. Figure 3-26 shows the application's form, with the names of all the controls. When the application runs, the user will enter the test scores into the TextBox controls. When the user clicks the calculateButton control, the application will calculate the average test score and display the result in the averageLabel control. The clearButton control will clear the contents of the TextBoxes and the averageLabel control. The exitButton control closes the application's form.

### Step 1: Start Visual Studio and begin a new Windows Forms Application project named Test Average.

### Step 2: Set up the application's form as shown in Figure 3-26. Notice that the form's Text property is set to Test Average. The names of the controls are shown in the figure. As you place each of the controls on the form, refer to Table 3-14 for the relevant property settings.
