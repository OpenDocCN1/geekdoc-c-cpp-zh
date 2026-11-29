# Possible Erroneous User Input

Technically, the user can type anything as the input value. ReadLine will accept it and pass it off to int's Parse method. This method assumes that the string contains a valid integer value. In this app, if the user types a noninteger value, a runtime logic error called an exception will occur and the app will terminate. The string processing techniques you'll learn in Chapter 16 can be used to check that the input is in the correct format before attempting to convert the string to an int. C# also offers a technology called exception handling that will help you make your apps more robust by enabling them to handle exceptions and continue executing. This is also known as making your app fault tolerant. We introduce exception handling in Section 8.4, then use it again in Chapter 10. We take a deeper look at exception handling in Chapter 13 and throughout the book.

# Assigning a Value to a Variable

In Line 16, the result of the call to int's Parse method (an int value) is placed in variable number1 by using the assignment operator, =. The statement is read as “number1 gets the value returned by int.Parse.” Operator = is a binary operator, because it works on two pieces of information. These are known as its operands—in this case, the operands are number1 and the result of the method call int.Parse. This statement is called an assignment statement, because it assigns a value to a variable. Everything to the right of the assignment operator, =, is always evaluated before the assignment is performed.

> Good Programming Practice 3.9
> Place spaces on either side of a binary operator to make the code more readable.

# 3.6.5 Prompting the User for Input and Reading a Value into number2

Line 18

```
Console.Write("Enter second integer: "); // prompt user
```

prompts the user to enter the second integer. Line 20

```
number2 = int.Parse(Console.ReadLine());
```

reads a second integer and assigns it to the variable number2.

# 3.6.6 Summing number1 and number2

Line 22

```
sum = number1 + number2; // add numbers
```

calculates the sum of number1 and number2 and assigns the result to variable sum by using the assignment operator, =. The statement is read as “sum gets the value of number1 + number2.” When number1 + number2 is encountered, the values stored in the variables are used in the calculation. The addition operator is a binary operator—its two operands are number1 and number2. Portions of statements that contain calculations are called expressions. In fact, an expression is any portion of a statement that has a value associated with it. For example, the value of the expression number1 + number2 is the sum of the numbers. Similarly, the value of the expression Console.ReadLine() is the string of characters typed by the user.