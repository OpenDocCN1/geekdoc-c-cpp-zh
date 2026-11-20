
## PROGRAMMING EXAMPLE: Largest Number

In this programming example, the method `larger` is used to determine the largest number from a set of numbers, in this case, the largest number from a set of 10 numbers. You can easily modify this program to accommodate any set of numbers.

**Input:** A set of 10 numbers

**Output:** The largest of 10 numbers

## PROBLEM ANALYSIS AND ALGORITHM DESIGN

Suppose that the input data is:

15 20 7 8 28 21 43 12 35 3

Read the first number of the data set. Because this is the only number read to this point, you can assume that it is the largest number and call it max. Next, read the second number and call it num. Now compare max and num, and store the larger number into max. Now max contains the larger of the first two numbers. Next, read the third number. Compare it with max and store the larger number into max. At this point, max contains the largest of the first three numbers. Read the next number, compare it with max, and store the larger into max. Repeat this process for each remaining number in the data set. Eventually, max will contain the largest number in the data set. This discussion translates into the following algorithm:

- 1. Get the first number. Because this is the only number that you have read so far, it is the largest number so far. Save it in a variable called max.
- 2. For each remaining number in the list:
  - a. Get the next number. Store it in a variable called num.
  - b. Compare num and max. If max < num, then num is the new largest number; update the value of max by copying num into max. If max >= num, discard num; that is, do nothing.
- 3. Because max now contains the largest number, print it.

To find the larger of two numbers, the program uses the method larger.

## COMPLETE PROGRAM LISTING

```
//********************************************************
// Author: D.S. Malik
//
// Program: Largest number
// This program determines the largest number of a set of
// 10 numbers.
//********************************************************
```

```
import java.util.*;

public class LargestNumber
{
   static Scanner console = new Scanner(System.in);

   public static void main(String[] args)
   {
      double num; //variable to hold the current number
      double max; //variable to hold the larger number
      int count; //loop control variable

      System.out.println("Enter 10 numbers:");

      num = console.nextDouble(); //Step 1
      max = num; //Step 1

      for (count = 1; count < 10; count++) //Step 2
      {
         num = console.nextDouble(); //Step 2a
         max = larger(max, num); //Step 2b
      }

      System.out.println("The largest number is "
         + max); //Step 3
   }

   public static double larger(double x, double y)
   {
      double max;

      if (x >= y)
         max = x;
      else
         max = y;

      return max;
   }
}
```

Sample Run: (In this sample run, the user input is shaded.)

```
Enter 10 numbers:
10.5 56.34 73.3 42 22 67 88.55 26 62 11
The largest number is 88.55
```

## Void Methods

Void methods (methods that do not have a return data type) and value-returning methods have similar structures. Both have a heading part and a statement part. You can place user-defined void methods either before or after the method main. However, program execution always begins with the first statement in the method main. Because a void method does not return a value of a specific data type using the return statement, the return type of these methods can be considered void. In a void method, you can use the return statement without any value; it is typically to exit the method early. (Recall that if the compiler can determine that during execution certain statements in a program can never be reached, then it will generate syntax errors. So be careful when using a return statement in a void method.) Like value-returning methods, void methods may or may not have formal parameters.

Because void methods do not return a value of a data type, they are not used (that is, called) in an expression. A call to a void method is a stand-alone statement. Thus, to call a void method, you use the method name together with the actual parameters (if any) in a stand-alone statement. When a void method exits, control goes back to the calling environment at the statement immediately following the point where it was called. Before giving examples of void methods, next we give the syntax of void methods.

## METHOD DEFINITION

The definition of a void method with parameters has the following syntax:

```
modifier(s) void methodName(formal parameter list)
{
 statements
}
```

The formal parameter list may be empty, in which case, in the method heading, the empty parentheses are still needed.

## FORMAL PARAMETER LIST

A formal parameter list has the following syntax:

```
dataType variable, dataType variable, ...
```

## METHOD CALL

A method call has the following syntax:

```
methodName (actual parameter list);
```

If the formal parameter list is empty, then in the method call statement, empty parentheses are still needed, that is, in this case the method call is methodName (); .

## ACTUAL PARAMETER LIST

An actual parameter list has the following syntax:

```
expression or variable, expression or variable, ...
```

As with value-returning methods, in a method call the number of actual parameters, together with their data types, must match the formal parameters in the order given. Actual and formal parameters have a one-to-one correspondence. A method call causes the body of the called method to execute. Two examples of void methods with parameters follow.

## EXAMPLE 7-5

Consider the following method heading:

```
public static void funexp(int a, double b, char c, String name)
```

The method funexp has four formal parameters: (1) a, a parameter of type int; (2) b, a parameter of type double; (3) c, a parameter of type char, and (4) name, a parameter of type String.

## EXAMPLE 7-6

Consider the following method heading:

```
public static void expfun(int one, char two, String three, double four)
```

The method expfun has four formal parameters: (1) one, a parameter of type int; (2) two, a parameter of type char; (3) three, a parameter of type String, and (4) four, a parameter of type double.

Parameters provide a communication link between the calling method (such as main) and the called method. They enable methods to manipulate different data each time they are called.

## EXAMPLE 7-7

Suppose that you want to print a pattern (a triangle of stars) similar to the following:

![](img/385f0ac1812333f7bf8ea10e955cbe13_445_0.png)

The first line has one star with some blanks before the star, the second line has two stars, some blanks before the stars, and a blank between the stars, and so on. Let's write the method printStars, which has two parameters: a parameter to specify the number of blanks before the stars in a line and another parameter to specify the number of stars in a line. The definition of the method printStars is:

```java
public static void printStars(int blanks, int starsInLine)
{
    int count = 1;

    //print the number of blanks before the stars in a line
    for (count = 1; count <= blanks; count++)
        System.out.print(" ");

    //print the number of stars with a blank between stars
    for (count = 1; count <= starsInLine; count++)
        System.out.print("* ");

    System.out.println();
} //end printStars
```

The first parameter, blanks, determines how many blanks to print preceding the star(s); the second parameter, starsInLine, determines how many stars to print in a line. If the value of the parameter blanks is 30, for instance, then the first for loop in the method printStars executes 30 times and prints 30 blanks. Also, because you want to print spaces between the stars, every iteration of the second for loop in the method printStars prints the string "* " (Line 30)—a blank followed by a star.

Next consider the following statements:

```java
int numberOfLines = 15;
int counter = 1;
int numberOfBlanks = 30;

for (counter = 1; counter <= numberOfLines; counter++)
{
    printStars(numberOfBlanks, counter);
    numberOfBlanks--;
}
```

The for loop calls the method printStars. Every iteration of this for loop specifies the number of blanks followed by the number of stars to print in a line, using the variables numberOfBlanks and counter. Every invocation of the method printStars receives one fewer blank and one more star than the previous call. For example, the first iteration of the for loop in the method main specifies 30 blanks and 1 star (which are passed as the parameters, numberOfBlanks and counter, to the method printStars). The for loop then decrements the number of blanks by 1 by executing the statement numberOfBlanks--. At the end of the for loop, the number of stars is incremented by 1 for the next iteration. This is done by executing the update statement, counter++, in the for statement, which increments the value of the variable counter by 1. In other words, the second call of the method printStars receives 29 blanks and 2 stars as parameters. Thus, the previous statements will print a triangle of stars consisting of 15 lines.
