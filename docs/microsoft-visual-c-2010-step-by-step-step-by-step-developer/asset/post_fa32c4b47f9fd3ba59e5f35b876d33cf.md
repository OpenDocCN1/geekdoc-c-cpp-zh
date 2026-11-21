
- 7. On the Debug menu, click Start Without Debugging to build and run the program. The program runs in a console window and displays the following messages:

calculateFee using hardcoded values
Fee is 400

The run method called the version of calculateFee that takes no parameters rather than either of the implementations that take optional parameters. This is because this is the version that most closely matches the method call.

Press any key to close the console window and return to Visual Studio.

- 8. In the run method, modify the statement that calls calculateFee as shown in bold type in this code sample:

```
public void run()
{
    double fee = calculateFee(650.0);
    Console.WriteLine("Fee is {0}", fee);
}
```

- 9. On the Debug menu, click Start Without Debugging to build and run the program. The program displays the following messages:

calculateFee using one optional parameter
Fee is 650

This time, the run method called the version of calculateFee that takes one optional parameter. As before, this is because this is the version that most closely matches the method call.

Press any key to close the console window and return to Visual Studio.

- 10. In the run method, modify the statement that calls calculateFee again:

```
public void run()
{
    double fee = calculateFee(500.0, 3);
    Console.WriteLine("Fee is {0}", fee);
}
```

- 11. On the Debug menu, click Start Without Debugging to build and run the program. The program displays the following messages:

calculateFee using two optional parameters
Fee is 1500

As you might expect from the previous two cases, the run method called the version of calculateFee that takes two optional parameters.

Press any key to close the console window and return to Visual Studio.

- 12. In the run method, modify the statement that calls calculateFee and specify the dailyRate parameter by name:

```
public void run()
{
    double fee = calculateFee(dailyRate : 375.0);
    Console.WriteLine("Fee is {0}", fee);
}
```

- 13. On the Debug menu, click Start Without Debugging to build and run the program. The program displays the following messages:

```
calculateFee using one optional parameter
Fee is 375
```

As earlier, the run method called the version of calculateFee that takes one optional parameter. Changing the code to use a named argument does not change the way in which the compiler resolves the method call in this example. Press any key to close the console window and return to Visual Studio.

- 14. In the run method, modify the statement that calls calculateFee and specify the noOfDays parameter by name:

```
public void run()
{
    double fee = calculateFee(noOfDays : 4);
    Console.WriteLine("Fee is {0}", fee);
}
```

- 15. On the Debug menu, click Start Without Debugging to build and run the program. The program displays the following messages:

```
calculateFee using two optional parameters
Fee is 2000
```

This time the run method called the version of calculateFee that takes two optional parameters. The method call has omitted the first parameter (dailyRate) and specified the second parameter by name. This is the only version of the calculateFee method that matches the call. Press any key to close the console window and return to Visual Studio.

- 16. Modify the implementation of the calculateFee method that takes two optional parameters. Change the name of the first parameter to theDailyRate and update the return statement, as shown in bold type in the following code:

```
private double calculateFee(double theDailyRate = 500.0, int noOfDays = 5)
{
    Console.WriteLine("calculateFee using two optional parameters");
    return theDailyRate * noOfDays;
}
```

- 17. In the run method, modify the statement that calls calculateFee and specify the theDailyRate parameter by name:

```
public void run()
{
   double fee = calculateFee(theDailyRate : 375);
   Console.WriteLine("Fee is {0}", fee);
}
```

- 18. On the Debug menu, click Start Without Debugging to build and run the program.

The program displays the following messages:
calculateFee using two optional parameters
Fee is 1875

The previous time that you specified the fee but not the daily rate (step 13), the run method called the version of calculateFee that takes one optional parameter. This time the run method called the version of calculateFee that takes two optional parameters. In this case, using a named argument has changed the way in which the compiler resolves the method call. If you specify a named argument, the compiler compares the argument name to the names of the parameters specified in the method declarations and selects the method that has a parameter with a matching name.

Press any key to close the console window and return to Visual Studio.

In this chapter, you learned how to define methods to implement a named block of code. You saw how to pass parameters into methods and how to return data from methods. You also saw how to call a method, pass arguments, and obtain a return value. You learned how to define overloaded methods with different parameter lists, and you saw how the scope of a variable determines where it can be accessed. Then you used the Visual Studio 2010 debugger to step through code as it runs. Finally, you learned how to write methods that take optional parameters and how to call methods by using named parameters.

- If you want to continue to the next chapter
- Keep Visual Studio 2010 running, and turn to Chapter 4.

- If you want to exit Visual Studio 2010 now
- On the File menu, click Exit. If you see a Save dialog box, click Yes and save the project.

## Chapter 3 Quick Reference

| To | Do this |
| --- | --- |
| Declare a method | Write the method inside a class. For example:<br>int addValues(int leftHandSide, int rightHandSide)<br>{<br>... <br>} |
| Return a value from inside a method | Write a return statement inside the method. For example:<br>return leftHandSide + rightHandSide; |
| Return from a method before the end of the method | Write a return statement inside the method. For example:<br>return; |
| Call a method | Write the name of the method, together with any arguments between<br>parentheses. For example:<br>addValues(39, 33); |
| Use the Generate Method Stub Wizard | Right-click a call to the method, and then click Generate Method Stub on<br>the shortcut menu. |
| Display the Debug toolbar | On the View menu, point to Toolbars, and then click Debug. |
| Step into a method | On the Debug toolbar, click Step Into.<br>or<br>On the Debug menu, click Step Into. |
| Step out of a method | On the Debug toolbar, click Step Out.<br>or<br>On the Debug menu, click Step Out. |
| Specify an optional parameter to a method | Provide a default value for the parameter in the method declaration. For<br>example:<br>void optMethod(int first, double second = 0.0,<br>string third = "Hello")<br>{<br>... <br>} |
| Pass a method argument as a named parameter | Specify the name of the parameter in the method call. For example:<br>optMethod(first : 100, third : "World"); |

## Using Decision Statements

After completing this chapter, you will be able to:

- Declare Boolean variables.
- Use Boolean operators to create expressions whose outcome is either true or false.
- Write if statements to make decisions based on the result of a Boolean expression.
- Write switch statements to make more complex decisions.

In Chapter 3, "Writing Methods and Applying Scope," you learned how to group related statements into methods. You also learned how to use parameters to pass information to a method and how to use return statements to pass information out of a method. Dividing a program into a set of discrete methods, each designed to perform a specific task or calculation, is a necessary design strategy. Many programs need to solve large and complex problems. Breaking up a program into methods helps you understand these problems and focus on how to solve them one piece at a time. You also need to be able to write methods that selectively perform different actions depending on the circumstances. In this chapter, you'll see how to accomplish this task.

### Declaring Boolean Variables

In the world of C# programming (unlike in the real world), everything is black or white, right or wrong, true or false. For example, if you create an integer variable called x, assign the value 99 to x, and then ask, "Does x contain value 99?", the answer is definitely true. If you ask, "Is x less than 10?", the answer is definitely false. These are examples of Boolean expressions. A Boolean expression always evaluates to true or false.

> **Note** The answers to these questions are not necessarily definitive for all other programming languages. An unassigned variable has an undefined value, and you cannot, for example, say that it is definitely less than 10. Issues such as this one are a common source of errors in C and C++ programs. The Microsoft Visual C# compiler solves this problem by ensuring that you always assign a value to a variable before examining it. If you try to examine the contents of an unassigned variable, your program will not compile.
