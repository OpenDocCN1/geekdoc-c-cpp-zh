```
class Product
{
   static void Main()
   {
      int x; // stores first number to be entered by user
      int y; // stores second number to be entered by user
      int z; // stores third number to be entered by user
      int result; // product of numbers

      Console.Write("Enter first integer: "); // prompt for input
      x = int.Parse(Console.ReadLine()); // read first integer

      Console.Write("Enter second integer: "); // prompt for input
      y = int.Parse(Console.ReadLine()); // read second integer

      Console.Write("Enter third integer: "); // prompt for input
      z = int.Parse(Console.ReadLine()); // read third integer

      result = x * y * z; // calculate the product of the numbers
      Console.WriteLine("Product is {result}"); // display product
   } // end Main
} // end class Product
```

Enter first integer: 10
Enter second integer: 20
Enter third integer: 30
Product is 6000

Fig. 3.24 | Solution to Exercise 3.6. (Part 2 of 2.)

# Exercises

# 3.7 Fill in the blanks

+   a) Each using directive identifies a _____ containing classes that a C# app should be able to use.
+   b) _____ and _____ symbols in C# are meant for delimited comments.
+   c) Calculations are normally performed by _____ statements.
+   d) The arithmetic operators with the same precedence as multiplication are _____ and _____.
+   e) When parentheses in an arithmetic expression are nested, the _____ set of parentheses is evaluated first.
+   f) A location in the computer’s memory that may contain different values at various times throughout the execution of an app is called a(n) _____.

# 3.8 Write C# statements that accomplish each of the following tasks:

+   a) Display “Roll Number Student Name Grade” in a single line separated by tab stops.
+   b) Display a double quotation character (") in a string.
+   c) Declare a variable to store a string value initially.

# 3.9 State whether each of the following is true or false. If false, explain why.

+   a) IntelliSense lists various items that start with or contain the letters typed so far.
+   b) The following are all valid variable names: _under_bar_, #282134, ts, 37, her_sales, his_account_total, a, b, c and z2.
+   c) A valid C# arithmetic expression with no parentheses is evaluated from left to right.
+   d) The keyword void indicates that Main will not return a value after it completes its task.