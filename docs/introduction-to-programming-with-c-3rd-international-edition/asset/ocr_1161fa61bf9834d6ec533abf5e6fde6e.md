+   6.1 What are the benefits of using a function?
+   6.2 How do you define a function? How do you invoke a function?
+   6.3 How do you simplify the max function in Listing 6.1 using a conditional expression?
+   6.4 True or false? A call to a function with a void return type is always a statement itself, but a call to a value-returning function cannot be a statement by itself.
+   6.5 What is the return type of a main function?

+   6.6 What would be wrong with not writing a return statement in a value-returning function? Can you have a return statement in a void function? Does the return statement in the following function cause syntax errors?
+   ```cpp
+   void p(double x, double y)
+   {
+   cout << x << " " << y << endl;
+   return x + y;
+   }
+   ```

+   6.7 Define the terms parameter, argument, and function signature.

+   6.8 Write function headers (not the bodies) for the following functions:
+   a. Return a sales commission, given the sales amount and the commission rate.
+   b. Display the calendar for a month, given the month and year.
+   c. Return a square root of a number.
+   d. Test whether a number is even, and return true if it is.
+   e. Display a message a specified number of times.
+   f. Return the monthly payment, given the loan amount, number of years, and annual interest rate.
+   g. Return the corresponding uppercase letter, given a lowercase letter.

+   6.9 Identify and correct the errors in the following program:
+   ```cpp
+   int function1(int n)
+   {
+   cout << n;
+   }
+   
+   function2(int n, m)
+   {
+   n += m;
+   function1(3.4);
+   }
+   ```

# 6.5 Passing Arguments by Value

By default, the arguments are passed by value to parameters when invoking a function.

The power of a function is its ability to work with parameters. You can use max to find the maximum between any two int values. When calling a function, you need to provide arguments, which must be given in the same order as their respective parameters in the function signature. This is known as parameter order association. For example, the following function prints a character n times: