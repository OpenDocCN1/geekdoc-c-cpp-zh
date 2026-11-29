```
Console.Write("Enter second integer: "); // prompt user
// read second number from user
number2 = int.Parse(Console.ReadLine());

sum = number1 + number2; // add numbers

Console.WriteLine("Sum is {sum}"); // display sum
} // end Main
} // end class Addition
```

```
Enter first integer: 45
Enter second integer: 72
Sum is 117
```

**Fig. 3.14 |** Displaying the sum of two numbers input from the keyboard. (Part 2 of 2.)

# Comments

Lines 1–2

```
// Fig. 3.14: Addition.cs
// Displaying the sum of two numbers input from the keyboard.
```

state the figure number, file name and purpose of the app.

# Class Addition

Line 5

```
class Addition
```

begins the declaration of class Addition. Remember that the body of each class declaration starts with an opening left brace (line 6) and ends with a closing right brace (line 26).

# Function Main

The app begins execution with Main (lines 8–25). The left brace (line 9) marks the beginning of Main’s body, and the corresponding right brace (line 25) marks the end of Main’s body. Method Main is indented one level within class Addition’s body, and the code in the Main’s body is indented another level for readability.

# 3.6.1 Declaring the int Variable number1

Line 10

```
int number1; // declare first number to add
```

is a variable declaration statement specifying that number1 is type int—it will hold integer values (whole numbers such as 7, –11 and 0 and 31914). The range of values for an int is –2,147,483,648 (int.MinValue) to +2,147,483,647 (int.MaxValue). We’ll soon discuss types float, double and decimal, for specifying numbers with decimal points (as in 3.4, 0.0 and –11.19), and type char, for specifying characters. Variables of type float and double store approximations of real numbers in memory. Variables of type decimal store numbers with decimal points precisely (to 28–29 significant digits), so decimal variables are often used with monetary calculations—we use type decimal to represent the balance