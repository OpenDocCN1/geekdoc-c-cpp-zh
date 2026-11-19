# PROGRAMMING EXERCISES

# Sections 16.2–16.4

+   *16.1. (invalid_argument)Listing6.18gives the hex2Dec(const string& hexString) function that returns a decimal number from a hex string. Implement the hex2Dec function to throw an invalid_argument exception if the string is not a hex string. Write a test program that prompts the user to enter a hex number as a string and display the number in decimal.

+   *16.2. (invalid_argument)Programming Exercise 6.40 specifies the bin2Octal(const string& binaryString) function that returns an octal number from a binary string. Implement the bin2Octal function to throw an invalid_argument exception if the string is not a binary string. Write a test program that prompts the user to enter a binary number as a string and displays the octal number.

+   *16.3. (Modify the Course class) Rewrite the addStudent function in the Course class in Listing 11.16, Course.cpp to throw a runtime_error if the number of students exceeds the capacity.

+   *16.4. (Modify the Rational class) Rewrite the subscript operator function in the Rational class in Listing 14.8, RationalWithOperators.cpp to throw a runtime_error if the index is not 0 or 1.

# Sections 16.5–16.10

+   *16.5. (HexFormatException) Implement the hex2Dec function in Programming Exercise 16.1 to throw a HexFormatException if the string is not a hex string. Define a custom exception class named HexFormatException. Write a test program that prompts the user to enter a hex number as a string and displays the number in decimal.

+   *16.6. (BinaryFormatException) Implement the bin2Octal function in Programming Exercise 16.2 to throw a BinaryFormatException if the string is not a binary string. Define a custom exception class named BinaryFormatException. Write a test program that reads a binary number as a string, invokes the bin2Octal function, and displays the octal number.

+   *16.7. (Modify Rational class) Section 14.4, “Overloading the Subscript Operator [],” introduced how to overload the subscript operator [] in the Rational class. If the subscript is neither 0 nor 1, the function throws a runtime_error exception. Define a custom exception called IllegalSubscriptException and let the function operator throw an IllegalSubscriptException if the subscript is neither 0 nor 1. Write a test class with a try-catch block to handle this type of exception.

+   *16.8. (Modify StackOfIntegers class) In Section 10.9, “Case Study: The StackOfIntegers Class,” you defined a stack class for integers. Define a custom exception class named EmptyStackException and let the pop and peek functions throw an EmptyStackException if the stack is empty. Write a test program with a try-catch block to handle this type of exception.

+   *16.9. (Algebra: solve 3 x 3 linear equations) Programming Exercise 12.24 solves a 3 x 3 system of linear equation. Write the following function to solve the equation.