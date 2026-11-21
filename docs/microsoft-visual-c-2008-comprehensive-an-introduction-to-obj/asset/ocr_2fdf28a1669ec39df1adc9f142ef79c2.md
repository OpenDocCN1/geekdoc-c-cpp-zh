It's good programming practice to declare constants for any value that should never change; doing so makes your programs clearer. For example, when you declare a constant `const int INCHES_IN_A_FOOT = 12;` within a program, then you can use a statement such as the following:

```
lengthInInches = lengthInFeet * INCHES_IN_A_FOOT;
```

This statement is **self-documenting**; that is, even without a program comment, it is easy for someone reading your program to tell why you performed the calculation in the way you did.

![](bbox=[0.196, 0.275, 0.976, 0.49])

# ACCEPTING CONSOLE INPUT

When you write a program in which you assign values to variables and then manipulate those values, the output of the program is always the same. For example, no matter how many times you execute the SalesTax program in Figure 2-15, the two tax values are always calculated as $0.24 and $8.74. A more useful program would allow a user to input any price for which the tax could be calculated. A program that allows user input is an **interactive program**.

You can use the `Console.ReadLine()` method to accept user input from the keyboard. This method accepts all of the characters entered by a user until the user presses Enter. The characters can be assigned to a string. For example, the following statement accepts a user's input and stores it in the variable `myString`:

```
myString = Console.ReadLine();
```

If you want to use the data as a string—for example, if the input is a word or a name—then you simply use the variable to which you assigned the value. If you want to use the data as a number, then you must use a `Convert()` method to convert the input string to the proper type.

![](bbox=[0.196, 0.86, 0.976, 0.91])