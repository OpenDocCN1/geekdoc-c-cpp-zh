
## Perspective

Now that you have finished this chapter, you should be able to code and call methods. You should also be able to code event handlers for any event of a form or control. With those skills, you are well on your way toward developing programs at a professional level.

## Terms

- method
- access specifier
- private access specifier
- public access specifier
- return statement
- parameter
- parameter list
- signature
- overloading a method
- call a method
- argument
- argument list
- pass by value
- pass by reference
- event wiring
- delegate
- new keyword

## Exercise 6-1 Enhance the Future Value application

In this exercise, you'll enhance the Future Value application that you created in chapter 5 so it works like the one in figure 6-7.

### Create the CalculateFutureValue method

- 1. Open the application that's in the C:\C++ 2008\Chapter 06\FutureValue directory.
- 2. Add a method named CalculateFutureValue that works like the one in figure 6-7. To do that, type the start of the new method including its starting and ending braces. Then, move the related code from the btnCalculate_Click method to the block within the new method and modify it where necessary.
- 3. Modify the code in the btnCalculate_Click method so it calls the CalculateFutureValue method. As you enter the call to the method, note how the IntelliSense feature helps you enter the arguments.
- 4. Test the application to make sure this new method works correctly.

### Add an event handler for the TextChanged events

- 5. In the Form Designer, select the first text box. Then, click the Events button in the Properties Window to display the Events list for that text box. Review the events that are available.
- 6. Enter "ClearFutureValue" to the right of the TextChanged event and press Enter. When you do, the Code Editor will open and an event handler named ClearFutureValue will be created. Enter a statement that clears the Future Value text box as shown in figure 6-7.
- 7. Display the code in the header file for the form, expand the Windows Form Designer generated code region, and locate the statements that set the properties of the Monthly Investment text box. At the end of those statements, you’ll find a statement that wires the TextChanged event of this control to the ClearFutureValue event handler.
- 8. Return to the Form Designer and select the Yearly Interest Rate text box. Drop down the list for the TextChanged event of this control, and notice that the ClearFutureValue event handler is included in this list. Select this event handler to wire the event to it. Repeat this process for the Number of Years text box.
- 9. Run the application and perform a calculation. Then, change the value that’s displayed in one of the text boxes. When you do that, the value that’s displayed for the Future Value text box should be cleared.
- 10. When you’re sure the enhancements are working correctly, close the application.

## Exercise 6-2 Experiment with events

This exercise will give you a chance to experiment with events and the event wiring for the Future Value application.

### Generate and delete an event handler

- 1. Open the Future Value application that you enhanced in exercise 6-1.

- 2. In the Form Designer, double-click on the form to generate the handler for the default event of a form, which is the Load event. Then, delete this event handler in the Code Editor, and try to build and run the application. This should lead to three build errors.

- 3. Double-click on one of the error messages, which will lead you to the event wiring for the event handler. Then, delete that wiring, and try to build and run the application again. This time, it should work.

### Use a form event and two more control events

- 4. In the Form Designer, select the form, click the Events button in the Properties window, and double-click on the DoubleClick event to generate its event handler. Next, write the code for this handler so it sets the Text property for all four text boxes to an empty string. Then, test the application to make sure this works. (Be sure to double-click on the form, not on a control or the form's title bar.)

- 5. In the Form Designer, select the Monthly Investment text box. Next, select the MouseHover event, read its description, drop down its list, and select the ClearFutureValue event handler so it will be executed whenever the user lets the mouse hover over this text box. Then, test the application to make sure this works.

- 6. In the Form Designer, select the Yearly Interest Rate text box, and double-click on the DoubleClick event to generate its event handler. Next, write the code for this handler so it sets the value in the Yearly Interest Rate text box to 12. Then, test this enhancement.

- 7. Use your own imagination to work with other events. When you're through experimenting with events, close the application.

## How to handle exceptions and validate data

In the last two chapters, you learned how to code a Future Value application that calculates the future value of a series of monthly payments. However, if the user enters data that can’t be handled by this application, an exception will occur and the application will crash. In this chapter, you’ll learn how to prevent that from happening by handling any exceptions that occur and by validating data to prevent exceptions.

- An introduction to exceptions .................... 172
- How exceptions work .............................. 172
- How to display a dialog box ...................... 174
- How to use structured exception handling ......... 176
- How to catch an exception ........................ 176
- How to use the properties and methods of an exception ....... 178
- How to catch specific types of exceptions ........ 180
- How to throw an exception ........................ 182
- The Future Value application with exception handling ....... 184
- How to validate data ............................. 186
- How to validate a single entry ................... 186
- How to use generic methods to validate an entry ..... 188
- How to validate multiple entries ............... 190
- The Future Value application with data validation ........ 192
- The dialog boxes ................................. 192
- The code ......................................... 192
- Perspective ...................................... 196

### An introduction to exceptions

Before you learn how to handle exceptions, it’s helpful to know more about how exceptions work. In addition, it’s helpful to know how to display a dialog box that contains a message about an exception that has occurred. So that’s what you’ll learn in the two topics that follow.

### How exceptions work

It’s inevitable that your applications will encounter exceptions. For example, a user may enter data that’s not appropriate for the application. Then, if the application doesn’t check to be sure that the data is valid, the .NET runtime environment will throw an exception when it tries to work with that data. An exception is an object that’s created from the Exception class or one of its subclasses like the ones shown in figure 7-1. Exception objects represent errors that have occurred, and they contain information about those errors.

A well-coded application will catch any exceptions that might be thrown and handle them. This is known as exception handling. Exception handling can be as simple as notifying users that they must enter valid data. However, for more serious exceptions, exception handling may involve notifying users that the application is being shut down, saving as much data as possible, cleaning up resources, and exiting the application as smoothly as possible.

When you’re testing an application, it’s common to encounter exceptions that haven’t been handled. In that case, Visual Studio will display an Unhandled Exception window like the one shown in this figure. This window includes the name of the class for the exception, a brief message that describes the cause of the exception, and a button that lets you enter break mode.

All exceptions are subclasses of the Exception class. For example, the FormatException class is a subclass of the Exception class that represents a specific type of exception that occurs when a value of one data type can’t be converted to another data type. This exception can be thrown by the To methods of the Convert class or the Parse method of any class.

The ArithmeticException class is also a subclass of the Exception class. It represents an exception that occurs during an arithmetic, casting, or conversion operation. This class contains other subclasses, including the OverflowException and DivideByZeroException classes shown here. An overflow exception occurs when the result of an arithmetic, casting, or conversion operation is too large for the receiving variable. A divide-by-zero exception occurs if an application attempts to divide a number by zero.

For now, that’s all you need to know about the Exception hierarchy. As you progress through this book, though, you’ll learn about other types of exceptions. In chapter 17, for example, you’ll learn how to work with the exceptions that can occur when you’re working with data files. You’ll also learn more about subclasses and how they work in chapter 14.
