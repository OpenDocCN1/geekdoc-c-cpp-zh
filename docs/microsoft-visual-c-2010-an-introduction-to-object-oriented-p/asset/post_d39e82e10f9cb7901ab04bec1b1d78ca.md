
3. Save, compile, and run the program. The output looks like Figure 2-20.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_109_0.png)

Figure 2-20 Output of DemoVariables3 program

4. Change the value of the variable named value and try to predict the outcome. Run the program to confirm your prediction.

## Using Escape Sequences

Next, you will write a short program to demonstrate the use of escape sequences.

### To write a program using escape sequences:

- 1. Open a new file in your text editor and name it DemoEscapeSequences.
- 2. Enter the following code. The three WriteLine() statements demonstrate using escape sequences for tabs, a newline, and alerts.

```
using System;
public class DemoEscapeSequences
{
   public static void Main()
   {
      Console.WriteLine("This line\tcontains two\ttabs");
      Console.WriteLine
         ("This statement\ncontains a new line");
      Console.WriteLine("This statement sounds " +
         " three alerts\a\a\a");
   }
}
```

- 3. Save the program as DemoEscapeSequences.cs. Compile and test the program. Your output should look like Figure 2-21. Additionally, if your system has speakers and they are on, you should hear three “beep” sounds caused by the three alert characters: \a.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_110_0.png)

Figure 2-21 Output of DemoEscapeSequences program

## Writing a Program that Accepts User Input

In the next steps, you will write an interactive program that allows the user to enter two integer values. The program then calculates and displays their sum.

### To write the interactive addition program:

- 1. Open a new file in your editor. Type the first few lines needed for the Main() method of an InteractiveAddition class:
```
using System;
public class InteractiveAddition
{
   public static void Main()
   {
```

- 2. Add variable declarations for two strings that will accept the user's input values. Also, declare three integers for the numeric equivalents of the string input values and their sum.
```
string name, firstString, secondString;
int first, second, sum;
```

- 3. Prompt the user for his or her name, accept it into the name string, and then display a personalized greeting to the user, along with the prompt for the first integer value.
```
Console.Write("Enter your name....");
name = Console.ReadLine();
Console.Write("Hello {0}! Enter the first integer....", name);
```

- 4. Accept the user's input as a string, and then convert the input string to an integer.
```
firstString = Console.ReadLine();
first = Convert.ToInt32(firstString);
```

- 5. Add statements that prompt for and accept the second string and convert it to an integer.
```
Console.Write("Enter the second integer....");
secondString = Console.ReadLine();
second = Convert.ToInt32(secondString);
```

- 6. Assign the sum of the two integers to the sum variable and display all of the values. Add the closing curly brace for the Main() method and the closing curly brace for the class.
```
sum = first + second;
Console.WriteLine("{0}, the sum of {1} and {2} is {3}",
name, first, second, sum);
}
}
```

- 7. Save the file as InteractiveAddition.cs. Compile and run the program. When prompted, supply your name and any integers you want, and confirm that the result appears correctly. Figure 2-22 shows a typical run of the program.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_111_0.png)

Figure 2-22 Typical execution of InteractiveAddition program

## Chapter Summary

- • A constant is a data value that cannot be changed after a program is compiled; a value in a variable can change. C# provides for 15 basic built-in types of data. A variable declaration includes a data type, an identifier, an optional assigned value, and a semicolon.
- • You can display variable values by using the variable name within a WriteLine() or Write() method call. To make producing output easier, you can combine strings and variable values into a single Write() or WriteLine() statement by using a format string.
- • In C#, nine data types are considered integral data types—byte, sbyte, short, ushort, int, uint, long, ulong, and char.
- • C# supports three floating-point data types: float, double, and decimal. You can use format and precision specifiers to display floating-point data to a specified number of decimal places.
- • You use the binary arithmetic operators +, -, *, /, and % to manipulate values in your programs. Multiplication, division, and remainder always take place prior to addition or subtraction in an expression, unless you use parentheses to override the normal precedence. C# provides you with several shortcut arithmetic operators, including the binary operators +, -, *, /, and the unary prefix and postfix increment (++) and decrement (--) operators.
- • A bool variable can hold only one of two values—true or false. C# supports six comparison operators: >, <, >=, <=, ==, and !=. An expression containing a comparison operator has a Boolean value.
- • When you perform arithmetic with variables or constants of the same type, the result of the arithmetic retains the same type. When you perform arithmetic operations with operands of different types, C# chooses a unifying type for the result and implicitly converts nonconforming operands to the unifying type. You may explicitly override the unifying type imposed by C# by performing a cast.
- • You use the char data type to hold any single character. You place constant character values within single quotation marks. You can store any character—including nonprinting characters such as a backspace or a tab—in a char variable. To store these characters, you must use an escape sequence, which always begins with a backslash.
- • In C#, you use the string data type to hold a series of characters. The value of a string is expressed within double quotation marks. Although the == and != comparison operators can be used with strings that are assigned literal values, you also can use the Equals(), Compare(), CompareTo(), and Substring() methods and the Length property that belong to the String class.
- • Named constants are program identifiers whose values cannot change. Conventionally, their identifiers are all uppercase, with underscores inserted for readability. Enumerations are lists of named constants. The constants are integers by default, and frequently the list holds consecutive values.
- • You can use the Console.ReadLine() method to accept user input. Often you must use a Convert class method to change the input string into a usable data type.

## Key Terms

**Constant** describes data items whose values are fixed; constants can be unnamed literals or named.

A **literal constant** is a value that is taken literally at each use.

A **variable** is a named location in computer memory that can hold different values at different points in time.

A **data type** describes the format and size of a data item and defines what types of operations can be performed with the item.

**Intrinsic types** of data are basic types; C# provides 15 intrinsic types.

An **alias** is another name for something.

A **simple type** is one of the following in C#: byte, sbyte, short, ushort, int, uint, long, ulong, float, double, decimal, char, and bool.

A **variable declaration** is the statement that names a variable; it includes the data type that the variable will store, an identifier that is the variable's name, an optional assignment operator and assigned value when you want a variable to contain an initial value, and an ending semicolon.

The **assignment operator** is the equal sign (=); any value to the right of the assignment operator is assigned to, or taken on by, the variable to the left.

An **initialization** is an assignment made when a variable is declared.

An **assignment** is a statement that provides a variable with a value.

A **format string** is a string of characters that contains one or more placeholders for variable values.

A **placeholder** in a format string consists of a pair of curly braces containing a number that indicates the desired variable's position in a list that follows the string.

To **concatenate** strings is to join them together in a chain.

**Integral data types** are those that store whole numbers.

The nine integral types are byte, sbyte, short, ushort, int, uint, long, ulong, and char. The first eight always represent whole numbers, and the ninth type, char, is used for characters like 'A' or 'a'.

**Integers** are whole numbers.

A **floating-point** number is one that contains decimal positions.

A value's number of **significant digits** specifies the mathematical accuracy of the value.

A **float** data type can hold a floating-point number with as many as seven significant digits of accuracy.

A **double** data type can hold a floating-point number with 15 or 16 significant digits of accuracy.
