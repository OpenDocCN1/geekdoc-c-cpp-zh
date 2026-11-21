parameters, or when the types of the parameters differ. This capability is allowed so that, when you call a method, you can supply a comma-separated list of arguments, and the number and type of the arguments are used by the compiler to select one of the overloaded methods. However, note that although you can overload the parameters of a method, you can’t overload the return type of a method. In other words, you can’t declare two methods with the same name that differ only in their return type. (The compiler is clever, but not that clever.)

# Writing Methods

In the following exercises, you’ll create a method that calculates how much a consultant would charge for a given number of consultancy days at a fixed daily rate. You will start by developing the logic for the application and then use the Generate Method Stub Wizard to help you write the methods that are used by this logic. Next, you’ll run these methods in a Console application to get a feel for the program. Finally, you’ll use the Visual Studio 2010 debugger to step in and out of the method calls as they run.

# Develop the logic for the application

+   1. Using Visual Studio 2010, open the DailyRate project in the \\Microsoft Press\\Visual CSharp Step By Step\\Chapter 3\\DailyRate folder in your Documents folder.

+   2. In Solution Explorer, double-click the file Program.cs to display the code for the program in the Code and Text Editor window.

+   3. Add the following statements to the body of the run method, between the opening and closing braces:

```
double dailyRate = readDouble("Enter your daily rate: ");
int noOfDays = readInt("Enter the number of days: ");
writeFee(calculateFee(dailyRate, noOfDays));
```

The run method is called by the Main method when the application starts. (The way in which it is called requires an understanding of classes, which we look at in Chapter 7, “Creating and Managing Classes and Objects.”)

The block of code you have just added to the run method calls the readDouble method (which you will write shortly) to ask the user for the daily rate for the consultant. The next statement calls the readInt method (which you will also write) to obtain the number of days. Finally, the writeFee method (to be written) is called to display the results on the screen. Notice that the value passed to writeFee is the value returned by the calculateFee method (the last one you will need to write), which takes the daily rate and the number of days and calculates the total fee payable.