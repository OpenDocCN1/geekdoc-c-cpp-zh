
## COMPLETE PROGRAM LISTING

```java
//**************************************************
// Author: D. S. Malik
//
// Program Make Change: Given any amount of change expressed
// in cents, this program computes the number of half-dollars,
// quarters, dimes, nickels, and pennies to be returned,
// returning as many half-dollars as possible, then quarters,
// dimes, nickels, and pennies, in that order:
//**************************************************

import java.util.*;

public class MakeChange
{
   static Scanner console = new Scanner(System.in);

   static final int HALFDOLLAR = 50;
   static final int QUARTER = 25;
   static final int DIME = 10;
   static final int NICKEL = 5;

   public static void main(String[] args)
   {
      //declare variables
      int change;

      //Statements: Step 1 - Step 12
      System.out.print("Enter the change in cents: "); //Step 1
      change = console.nextInt(); //Step 2
      System.out.println();

      System.out.print("The change you entered is "
         + change); //Step 3

      System.out.print("The number of half dollars "
         + "to be returned is "
         + change / HALFDOLLAR); //Step 4

      change = change % HALFDOLLAR; //Step 5

      System.out.print("The number of quarters to be "
         + "returned is "
         + change / QUARTER); //Step 6

      change = change % QUARTER; //Step 7

      System.out.print("The number of dimes to be "
         + "returned is "
         + change / DIME); //Step 8

      change = change % DIME;                    //Step 9
      System.out.println("The number of nickels to be "
                   + "returned is " + change / NICKEL);   //Step 10
      change = change % NICKEL;                  //Step 11
      System.out.println("The number of pennies to be "
                   + "returned is " + change);           //Step 12
   }
}
```

Sample Run: (In this sample run, the user input is shaded.)
Enter the change in cents: 583
The change you entered is 583
The number of half dollars to be returned is 11
The number of quarters to be returned is 1
The number of dimes to be returned is 0
The number of nickels to be returned is 1
The number of pennies to be returned is 3

## QUICK REVIEW

- 1. A Java program is a collection of classes.
- 2. Every Java application program has a method called main.
- 3. A single-line comment starts with the pair of symbols // anywhere in the line. Multiple-line comments are enclosed between /* and */.
- 4. The compiler ignores comments.
- 5. In Java, identifiers are names of things.
- 6. A Java identifier consists of letters, digits, the underscore character (_), and the dollar sign ($) and must begin with a letter, underscore, or the dollar sign.
- 7. Reserved words cannot be used as identifiers in a program.
- 8. All reserved words in Java consist of lowercase letters (see Appendix A).
- 9. Java is case sensitive.
- 10. A data type is a set of values with a set of operations.
- 11. The three categories of primitive data types are integral, floating-point, and Boolean.
- 12. Integral data types are used to deal with integers.
- 13. There are five categories of integral data types—char, byte, short, int, and long.
- 14. The int data type is used to represent integers between -2147483648 (= -2^31) and 2147483647 (= 2^31 - 1). The memory allocated for the int data type is 4 bytes.
- 15. The data type short is used to represent integers between -32768 (= -2^15) and 32767 (2^15 - 1). The memory allocated for the short data type is 2 bytes.
- 16. Java uses the Unicode character set, which is a set of 65536 characters. The ASCII character set, which has 128 values, is a subset of Unicode. The first 128 characters of Unicode, 0-127, are the same as those of ASCII.
- 17. The collating sequence of a character is its preset number in the Unicode character data set.
- 18. The data types float and double are used to deal with floating-point numbers.
- 19. The data type float can be used in Java to represent any real number between -3.4E+38 and 3.4E+38. The memory allocated for the float data type is 4 bytes.
- 20. The data type double can be used in Java to represent any real number between -1.7E+308 and 1.7E+308. The memory allocated for the double data type is 8 bytes.
- 21. The maximum number of significant digits—that is, the number of decimal places—in float values is 6 or 7. The maximum number of significant digits in values belonging to the double type is 15. The maximum number of significant digits is called the precision.
- 22. Values of type float are called single precision, and values of type double are called double precision.
- 23. The arithmetic operators in Java are addition (+), subtraction (-), multiplication (*), division (/), and mod (%).
- 24. The mod operator, %, gives the remainder upon division.
- 25. All operands in an integral expression, or integer expression, are integers, and all operands in a floating-point expression are decimal numbers.
- 26. A mixed expression is an expression that consists of both integers and decimal numbers.
- 27. When evaluating an operator in an expression, an integer is treated as a floating-point number, with a decimal part of zero, only if the operator has mixed operands.
- 28. You can use the cast operator to explicitly treat values of one data type as another.
- 29. The class String is used to manipulate strings.
- 30. A string is a sequence of zero or more characters.
- 31. Strings in Java are enclosed in double quotation marks.
- 32. A string containing no characters is called a null or empty string.
- 33. The operator + can be used to concatenate two strings.
- 34. During program execution, the contents of a named constant cannot be changed.
- 35. A named constant is declared by using the reserved word final.
- 36. A named constant is initialized when it is declared.
- 37. All variables must be declared before they can be used.
- 38. Java may not automatically initialize all the variables you declare.
- 39. Every variable has a name, a value, a data type, and a size.
- 40. When a new value is assigned to a variable, the old value is overwritten.
- 41. Only an assignment statement or an input (read) statement can change the value of a variable.
- 42. Input from the standard input device is accomplished by using a Scanner object initialized to the standard input device.
- 43. If console is a Scanner object initialized to the standard input device, then the expression console.nextInt() retrieves the next integer from the standard input device. Similarly, the expression console.nextDouble() retrieves the next floating number, and the expression console.next() retrieves the next string from the standard input device.
- 44. When data is input in a program, the data items, such as numbers, are usually separated by blanks, lines, or tabs.
- 45. The increment operator, ++, increases the value of its operand by 1.
- 46. The decrement operator, --, decreases the value of its operand by 1.
- 47. Output of the program to the standard output device is accomplished by using the standard output object System.out and the methods print and println.
- 48. The character `\` is called the escape character.
- 49. The sequence `\n` is called the newline escape sequence.
- 50. A package is a collection of related classes. A class consists of methods, and a method is designed to accomplish a specific task.
- 51. The import statement is used to import the components of a package into a program. For example, the statement:
`import java.util.*;`
imports the (components of the) package java.util into the program.
- 52. In Java, import is a reserved word.
- 53. Because the primitive data types are directly part of the Java language, they do not require any import statement to use them.
- 54. The class String is contained in the package java.lang. You do not need to import classes from the package java.lang. The system automatically does it for you.
- 55. In Java, a semicolon is used to terminate a statement. The semicolon in Java is called the statement terminator.
- 56. A file containing a Java program always ends with the extension .java.
- 57. Prompt lines are executable statements that tell the user what to do.
- 58. Corresponding to five arithmetic operators +, -, *, /, and %, Java provides five compound operators +=, -=, *=, /=, and %=, respectively.

## EXERCISES

- 1. Mark the following statements as true or false.
  - a. An identifier can be any sequence of digits and letters.
  - b. In Java, there is no difference between a reserved word and a predefined identifier.
  - c. A Java identifier can start with a digit.
  - d. The operands of the modulus operator must be integers.
  - e. If the value of a is 4 and the value of b is 3, then after the statement a = b; the value of b is still 3.
  - f. In an output statement, the newline character may be a part of the string.
  - g. The following is a legal Java program:

```java
public class JavaProgram
{
   public static void main(String[] args)
   {
   }
}
```

  - h. In a mixed expression, all operands are converted to floating-point numbers.
  - i. Suppose x = 5. After the statement y = x++; executes, y is 5 and x is 6.
  - j. Suppose a = 5. After the statement +=a; executes, the value of a is still 5 because the value of the expression is not saved in another variable.

- 2. Which of the following are valid Java identifiers?
  - a. myFirstProgram
  - b. MIX-UP
  - c. JavaProgram2
  - d. quiz7
  - e. ProgrammingLecture2
  - f. 1footEquals12Inches
  - g. Mike'sFirstAttempt
  - h. Update Grade
  - i. 4th
  - j. New_Student

- 3. Which of the following is a reserved word in Java?
  - a. int
  - b. INT
  - c. Char
  - d. CHAR

- 4. What is the difference between a keyword and a user-defined identifier?
