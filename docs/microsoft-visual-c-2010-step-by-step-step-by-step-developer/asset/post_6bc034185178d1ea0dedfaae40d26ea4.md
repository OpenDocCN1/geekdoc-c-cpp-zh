
parameters, or when the types of the parameters differ. This capability is allowed so that, when you call a method, you can supply a comma-separated list of arguments, and the number and type of the arguments are used by the compiler to select one of the overloaded methods. However, note that although you can overload the parameters of a method, you can’t overload the return type of a method. In other words, you can’t declare two methods with the same name that differ only in their return type. (The compiler is clever, but not that clever.)

## Writing Methods

In the following exercises, you’ll create a method that calculates how much a consultant would charge for a given number of consultancy days at a fixed daily rate. You will start by developing the logic for the application and then use the Generate Method Stub Wizard to help you write the methods that are used by this logic. Next, you’ll run these methods in a Console application to get a feel for the program. Finally, you’ll use the Visual Studio 2010 debugger to step in and out of the method calls as they run.

## Develop the logic for the application

- 1. Using Visual Studio 2010, open the DailyRate project in the \\Microsoft Press\\Visual CSharp Step By Step\\Chapter 3\\DailyRate folder in your Documents folder.

- 2. In Solution Explorer, double-click the file Program.cs to display the code for the program in the Code and Text Editor window.

- 3. Add the following statements to the body of the run method, between the opening and closing braces:

```
double dailyRate = readDouble("Enter your daily rate: ");
int noOfDays = readInt("Enter the number of days: ");
writeFee(calculateFee(dailyRate, noOfDays));
```

The run method is called by the Main method when the application starts. (The way in which it is called requires an understanding of classes, which we look at in Chapter 7, “Creating and Managing Classes and Objects.”)

The block of code you have just added to the run method calls the readDouble method (which you will write shortly) to ask the user for the daily rate for the consultant. The next statement calls the readInt method (which you will also write) to obtain the number of days. Finally, the writeFee method (to be written) is called to display the results on the screen. Notice that the value passed to writeFee is the value returned by the calculateFee method (the last one you will need to write), which takes the daily rate and the number of days and calculates the total fee payable.

Note You have not yet written the readDouble, readInt, writeFee, or calculateFee method, so IntelliSense does not display these methods when you type this code. Do not try to build the application yet, because it will fail.

## Write the methods using the Generate Method Stub Wizard

- 1. In the Code and Text Editor window, right-click the readDouble method call in the run method.

A shortcut menu appears that contains useful commands for generating and editing code, as shown here:

![](img/d9ef2aad03011fc9c19e1bfdac39751d_87_0.png)

- 2. On the shortcut menu, point to Generate and then click Method Stub.

Visual Studio examines the call to the readDouble method, ascertains the type of its parameters and return value, and generates a method with a default implementation, like this:

```
private double readDouble(string p)
{
    throw new NotImplementedException();
}
```

The new method is created with the private qualifier, which is described in Chapter 7. The body of the method currently just throws a `NotImplementedException`. (Exceptions are described in Chapter 6.) You will replace the body with your own code in the next step.

- 3. Delete the `throw new NotImplementedException();` statement from the `readDouble` method, and replace it with the following lines of code:

```
Console.Write(p);
string line = Console.ReadLine();
return double.Parse(line);
```

This block of code displays the string in variable `p` to the screen. This variable is the string parameter passed in when the method is called, and it contains a message prompting the user to type in the daily rate.

> Note The `Console.Write` method is similar to the `Console.WriteLine` statement that you have used in earlier exercises, except that it does not output a newline character after the message.

The user types a value, which is read into a `string` by using the `ReadLine` method and converted to a `double` by using the `double.Parse` method. The result is passed back as the return value of the method call.

> Note The `ReadLine` method is the companion method to `WriteLine`; it reads user input from the keyboard, finishing when the user presses the Enter key. The text typed by the user is passed back as the return value. The text is returned as a string value.

- 4. In the `run` method, right-click the call to the `readInt` method in the `run` method, point to `Generate`, and then click `Method Stub` to generate the `readInt` method.

The `readInt` method is generated, like this:

```
private int readInt(string p)
{
    throw new NotImplementedException();
}
```

- 5. Replace the `throw new NotImplementedException();` statement in the body of the `readInt` method with the following code:

```
Console.Write(p);
string line = Console.ReadLine();
return int.Parse(line);
```

This block of code is similar to the code for the readDouble method. The only difference is that the method returns an int value, so the string typed by the user is converted to a number by using the int.Parse method.

- 6. Right-click the call to the calculateFee method in the run method, point to Generate, and then click Method Stub.

The calculateFee method is generated, like this:

```
private object calculateFee(double dailyRate, int noOfDays)
{
    throw new NotImplementedException();
}
```

Notice in this case that Visual Studio uses the name of the arguments passed in to generate names for the parameters. (You can of course change the parameter names if they are not suitable). What is more intriguing is the type returned by the method, which is object. Visual Studio is unable to determine exactly which type of value should be returned by the method from the context in which it is called. The object type just means a “thing,” and you should change it to the type you require when you add the code to the method. You will learn more about the object type in Chapter 7.

- 7. Change the definition of the calculateFee method so that it returns a double, as shown in bold type here:

```
private double calculateFee(double dailyRate, int noOfDays)
{
    throw new NotImplementedException();
}
```

- 8. Replace the body of the calculateFee method with the following statement, which calculates the fee payable by multiplying the two parameters together and then returns it:

```
return dailyRate * noOfDays;
```

- 9. Right-click the call to the writeFee method in the run method, and then click Generate Method Stub.

Note that Visual Studio uses the definition of the calculateFee method to work out that its parameter should be a double. Also, the method call does not use a return value, so the type of the method is void:

```
private void writeFee(double p)
{
    ...
}
```

> Tip If you feel sufficiently comfortable with the syntax, you can also write methods by typing them directly into the Code and Text Editor window. You do not always have to use the Generate menu option.

- 10. Type the following statements inside the writeFee method:

```
Console.WriteLine("The consultant's fee is: {0}", p * 1.1);
```

> Note This version of the WriteLine method demonstrates the use of a format string. The text {0} in the string used as the first argument to the WriteLine method is a placeholder that is replaced with the value of the expression following the string (p * 1.1) when it is evaluated at run time. Using this technique is preferable to alternatives, such as converting the value of the expression p * 1.1 to a string and using the + operator to concatenate it to the message.

- 11. On the Build menu, click Build Solution.

## Refactoring Code

A very useful feature of Visual Studio 2010 is the ability to refactor code.

Occasionally, you will find yourself writing the same (or similar) code in more than one place in an application. When this occurs, highlight the block of code you have just typed, and on the Refactor menu, click Extract Method. The Extract Method dialog box appears, prompting you for the name of a new method to create containing this code. Type a name, and click OK. The new method is created containing your code, and the code you typed is replaced with a call to this method. Extract Method is also intelligent enough to work out whether the method should take any parameters and return a value.

## Test the program

- 1. On the Debug menu, click Start Without Debugging.

Visual Studio 2010 builds the program and then runs it. A console window appears.

- 2. At the Enter your daily rate prompt, type 525 and then press Enter.

- 3. At the Enter the number of days prompt, type 17 and then press Enter.

The program writes the following message to the console window:

The consultant's fee is: 9817.5

- 4. Press the Enter key to close the application and return to the Visual Studio 2010 programming environment.
