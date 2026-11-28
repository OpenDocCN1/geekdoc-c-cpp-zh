3.32 What value will be displayed in the message box when the following code segment is executed?

double apples = 12.0;

MessageBox.Show(apples.ToString("n0"));

3.33 Examine the following integer variables and specify the number of leading zeros to use with the d or D format strings so that all the numbers are equal in width.

int valueA = 234, valueB = 56, valueC = 7, valueD = 89123;

3.34 Write a programming statement that uses the ToString method of a variable named millimeters so that it displays a precision of four digits after the decimal point in fixed-point scientific format.

# 3.7 Simple Exception Handling

**CONCEPT:** An exception is an unexpected error that happens while a program is running. If an exception is not handled by the program, the program will abruptly halt.

An exception is an unexpected error that occurs while a program is running, causing the program to halt if the error is not properly dealt with. Exceptions are usually caused by circumstances that are beyond the programmer's control. For example, suppose the user has entered a value into a TextBox, and that value is expected to be a number. The program uses one of the Parse methods to convert the control's Text property to a numeric data type, but the string contains invalid characters and it cannot be converted. The Parse method cannot continue, so an exception occurs. (To use the proper terminology, we say that a method throws an exception when an unexpected error occurs and it cannot continue operating.)

Let's look at an example. If you have completed the Fuel Economy project from Tutorial 3-2, open it in Visual Studio and then either click the Start Debugging button or press F5 to run the application. On the application's form, enter 300 for the number of miles driven and then enter a nonnumeric sequence of characters for the gallons of gas used. Figure 3-22 shows an example where the user entered wxyz. Then, click the Calculate MPG button. Because the invalid string that you entered for the gallons of gas cannot be converted to a double, an exception is thrown. The application stops running and Visual Studio goes into a special mode known as break mode. The window shown in Figure 3-23 is displayed, and the line of code that was executing when the exception was thrown is highlighted.

# Figure 3-22 Invalid data entered for gallons

![](bbox=[0.38, 0.77, 0.66, 0.94])