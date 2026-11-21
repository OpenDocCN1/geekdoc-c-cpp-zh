# # The Future Value application with data validation

In figure 7-7, you saw a version of the Future Value application that used structured exception handling to catch all exceptions that might be thrown. Now, you'll see an improved version of this application that includes code that validates the user entries. This code prevents format and overflow exceptions from being thrown, and it provides more descriptive messages to the user.

# ## The dialog boxes

Figure 7-11 shows the dialog boxes that are displayed when the user enters invalid data. For example, the first dialog box is displayed if the user doesn't enter a value for the Yearly Interest Rate text box. In contrast, the last dialog box is displayed if an exception that hasn't been anticipated is thrown. To test this dialog box, you can code a throw statement within the code for the Future Value application as shown in figure 7-6.

# ## The code

Figure 7-12 shows the code for this version of the Future Value application. To start, the btnCalculate_Click method contains an exception handler that catches and handles any unanticipated exceptions. Within the try block, an if statement checks whether the IsValidData method returns a true value. If it does, the future value is calculated and displayed. Otherwise, none of the statements within the if block are executed. However, the data validation method that detected the error will display a dialog box with an appropriate message and move the focus to the appropriate text box.

The IsValidData method checks all three of the text boxes on the form to make sure they contain valid numeric entries. Within this method, a method named IsInt32 is called to check that the user entered a valid int value into the Number of Years text box. This method works much like the IsDecimal method.

Each method in this application performs a specific task. For example, the btnCalculate_Click method contains the code that gets the values from the form and displays values on the form. The IsValidData, IsPresent, IsDecimal, IsInt32, and IsWithinRange methods contain the code that validates the data that's entered by the user. And the CalculateFutureValue method contains the code that performs the calculation. This is a good design because it leads to code that's reusable and easy to maintain.

However, this code could be more efficient. For example, if the user enters a valid decimal value in the Monthly Investment text box, the value is converted to a decimal three times: once by the IsDecimal method, once by the IsWithinRange method, and once by the btnCalculate_Click method. For most applications, however, the benefits that result from being able to reuse and easily maintain this code far outweigh any performance issues.