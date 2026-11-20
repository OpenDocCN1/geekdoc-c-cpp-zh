
- Java applies the operators in arithmetic expressions in a precise sequence determined by the rules of operator precedence (p. 54).
- When we say that operators are applied from left to right, we're referring to their associativity (p. 54). Some operators associate from right to left.
- Redundant parentheses (p. 56) can make an expression clearer.

## Section 2.8 Decision Making: Equality and Relational Operators

- The if statement (p. 56) makes a decision based on a condition's value (true or false).
- Conditions in if statements can be formed by using the equality (== and !=) and relational (>, >= and <) operators (p. 56).
- An if statement begins with keyword if followed by a condition in parentheses and expects one statement in its body.
- The empty statement (p. 59) is a statement that does not perform a task.

## Self-Review Exercises

### 2.1 Fill in the blanks in each of the following statements:

- a) A(n) ______ begins the body of every method, and a(n) ______ ends the body of every method.
- b) The ______ statement is used to make decisions.
- c) ______ begins an end-of-line comment.
- d) ______ and ______ are called white space.
- e) ______ are reserved for use by Java.
- f) Java applications begin execution at method ______.
- g) Methods ______, ______ and ______ display information in a command window.

### 2.2 State whether each of the following is true or false. If false, explain why.

- a) Comments cause the computer to print the text after the // on the screen when the program executes.
- b) All variables must be given a type when they're declared.
- c) Java considers the variables number and NUMBER to be identical.
- d) The remainder operator (%) can be used only with integer operands.
- e) The arithmetic operators *, /, %, + and - all have the same level of precedence.

### 2.3 Write statements to accomplish each of the following tasks:

- a) Declare variables c, thisIsAVariable, q76334 and number to be of type int.
- b) Prompt the user to enter an integer.
- c) Input an integer and assign the result to int variable value. Assume Scanner variable input is used to read a value from the keyboard.
- d) Print "This is a Java program" on one line in the command window. Use method System.out.println.
- e) Print "This is a Java program" on two lines in the command window. The first line should end with Java. Use method System.out.println.
- f) Print "This is a Java program" on two lines in the command window. The first line should end with Java. Use method System.out.printf and two %s format specifiers.
- g) If the variable number is not equal to 7, display "The variable number is not equal to 7".

### 2.4 Identify and correct the errors in each of the following statements:

- a) if ( c < 7 );
     System.out.println( "c is less than 7" );
- b) if ( c > 7 )
     System.out.println( "c is equal to or greater than 7" );

### 2.5 Write declarations, statements or comments that accomplish each of the following tasks:

- a) State that a program will calculate the product of three integers.
- b) Create a Scanner called input that reads values from the standard input.
- c) Declare the variables x, y, z and result to be of type int.
- d) Prompt the user to enter the first integer.
- e) Read the first integer from the user and store it in the variable x.
- f) Prompt the user to enter the second integer.
- g) Read the second integer from the user and store it in the variable y.
- h) Prompt the user to enter the third integer.
- i) Read the third integer from the user and store it in the variable z.
- j) Compute the product of the three integers contained in variables x, y and z, and assign the result to the variable result.
- k) Display the message "Product is" followed by the value of the variable result.

### 2.6 Using the statements you wrote in Exercise 2.5, write a complete program that calculates and prints the product of three integers.

## Answers to Self-Review Exercises

### 2.1

- a) Left brace ({), right brace (}). b) if. c) //. d) Space characters, newlines and tabs.
- e) keywords. f) main. g) System.out.print. h) System.out.println and System.out.printf.

### 2.2

- a) False. Comments do not cause any action to be performed when the program executes. They're used to document programs and improve their readability.
- b) True.
- c) False. Java is case sensitive, so these variables are distinct.
- d) False. The remainder operator can also be used with noninteger operands in Java.
- e) False. The operators /, * and % are higher precedence than operators + and -.

### 2.3

- a) int c; thisIsAVariable, q76354, number;
   or
   ```java
   int c;
   int thisIsAVariable;
   int q76354;
   int number;
   ```
- b) System.out.print( "Enter an integer: " );
- c) value = input.nextInt();
- d) System.out.println( "This is a Java program" );
- e) System.out.println( "This is a Java
  program" );
- f) System.out.printf( "%s\n%s\n", "This is a Java", "program" );
- g) if ( number != 7 )
   System.out.println( "The variable number is not equal to 7" );

### 2.4

- a) Error: Semicolon after the right parenthesis of the condition ( c < 7 ) in the if.
  Correction: Remove the semicolon after the right parenthesis. [Note: As a result, the output statement will execute regardless of whether the condition in the if is true.]
- b) Error: The relational operator => is incorrect. Correction: Change => to >=

### 2.5

- a) // Calculate the product of three integers
- b) Scanner input = new Scanner( System.in );
- c) int x, y, z, result;
   or
   ```java
   int x;
   int y;
   int z;
   int result;
   ```
- d) System.out.print( "Enter first integer: " );
- e) x = input.nextInt();
- f) System.out.print( "Enter second integer: " );
- g) y = input.nextInt();
- h) System.out.print( "Enter third integer: " );
- i) z = input.nextInt();
- j) result = x * y * z;
- k) System.out.printf( "Product is %d\n", result );

### 2.6 The solution to Self-Review Exercise 2.6 is as follows:

```java
// Ex. 2.6: Product.java
// Calculate the product of three integers.
import java.util.Scanner; // program uses Scanner

public class Product
{
   public static void main( String[] args )
   {
      // create Scanner to obtain input from command window
      Scanner input = new Scanner( System.in );

      int x; // first number input by user
      int y; // second number input by user
      int z; // third number input by user
      int result; // product of numbers

      System.out.print( "Enter first integer: " ); // prompt for input
      x = input.nextInt(); // read first integer
      System.out.print( "Enter second integer: " ); // prompt for input
      y = input.nextInt(); // read second integer
      System.out.print( "Enter third integer: " ); // prompt for input
      z = input.nextInt(); // read third integer

      result = x * y * z; // calculate product of numbers

      System.out.printf( "Product is %d\n", result );
   } // end method main
} // end class Product
```

```
Enter first integer: 10
Enter second integer: 20
Enter third integer: 30
Product is 6000
```

## Exercises

### 2.7 Fill in the blanks in each of the following statements:

- a) _______ are used to document a program and improve its readability.
- b) A decision can be made in a Java program with a(n) _______.
- c) Calculations are normally performed by ______ statements.
- d) The arithmetic operators with the same precedence as multiplication are ______ and ______.
- e) When parentheses in an arithmetic expression are nested, the ______ set of parentheses is evaluated first.
- f) A location in the computer's memory that may contain different values at various times throughout the execution of a program is called a(n) ______.

### 2.8 Write Java statements that accomplish each of the following tasks:

- a) Display the message "Enter an integer: ", leaving the cursor on the same line.
- b) Assign the product of variables b and c to variable a.
- c) Use a comment to state that a program performs a sample payroll calculation.

### 2.9 State whether each of the following is true or false. If false, explain why.

- a) Java operators are evaluated from left to right.
- b) The following are all valid variable names: under_bar_, $928134, t5, j7, her_sales5, his_$account_total, a, b5, c, z and z2.
- c) A valid Java arithmetic expression with no parentheses is evaluated from left to right.
- d) The following are all invalid variable names: 3g, 87, 67h2, h22 and 2h.

### 2.10 Assuming that x = 2 and y = 3, what does each of the following statements display?

- a) System.out.printf( "x = %d\n", x );
- b) System.out.printf( "Value of %d + %d is %d\n", x, x, ( x + x ) );
- c) System.out.printf( "x = " );
- d) System.out.printf( "%d %d\n", ( x + y ), ( y + x ) );

### 2.11 Which of the following Java statements contain variables whose values are modified?

- a) p = i + j + k + 7;
- b) System.out.println( "variables whose values are modified" );
- c) System.out.println( "a = 5" );
- d) value = input.nextInt();

### 2.12 Given that y = ax^3 + 7, which of the following are correct Java statements for this equation?

- a) y = a * x * x * x + 7;
- b) y = a * x * x * ( x + 7 );
- c) y = ( a * x ) * x * ( x + x + 7 );
- d) y = ( a * x ) * x * x + 7;
- e) y = a * ( x * x * x ) + 7;
- f) y = a * x * ( x + x + 7 );

### 2.13 State the order of evaluation of the operators in each of the following Java statements, and show the value of x after each statement is performed:

- a) x = 7 + 3 * 6 / 2 - 1;
- b) x = 2 % 2 + 2 * 2 - 2 / 2;
- c) x = ( 3 * 9 * ( 3 + ( 9 * 3 / ( 3 ) ) ) );

### 2.14 Write an application that displays the numbers 1 to 4 on the same line, with each pair of adjacent numbers separated by one space. Use the following techniques:

- a) Use one System.out.print statement.
- b) Use four System.out.print statements.
- c) Use one System.out.printf statement.

### 2.15 (Arithmetic) Write an application that asks the user to enter two integers, obtains them from the user and prints their sum, product, difference and quotient (division). Use the techniques shown in Fig. 2.7.
