
incorrect order; (b) the method calls are incorrect; (c) the logical expression in the while loop is incorrect; and (d) method definitions are incorrect. Rewrite the program so that it works correctly. Your program must be properly indented. (Note that the program is menu driven and allows the user to run the program as long as the user wishes.)

```java
import java.util.*;

public class Ch7_PrExercise5
{
   static Scanner console = new Scanner(System.in);

   public static void main(String[] args)
   {
      double radius;
      double height;

      System.out.println("This program can calculate "
         + "the area of a rectangle, the area "
         + "of a circle, or volume of a cylinder.");
      System.out.println("To run the program enter: ");
      System.out.println("1: To find the area of a rectangle.");
      System.out.println("2: To find the area of a circle.");
      System.out.println("3: To find the volume of a cylinder.");
      System.out.println("-1: To terminate the program.");
      choice = console.nextInt();
      System.out.println();

      int choice;

      while (choice == -1)
      {
         case 1:
            System.out.print("Enter the radius of the base and "
               + "the height of the cylinder: ");
            radius = console.nextDouble();
            height = console.nextDouble();
            System.out.println();

            System.out.printf("Area = %.2f%n",
               circle(length, height));
            break;

         case 3:
            double length, width;
            System.out.print("Enter the radius of the circle: ");
            radius = console.nextDouble();
            System.out.println();
System.out.printf("Area = %.2f%n", rectangle(radius));
break;
case 2:
System.out.print("Enter the length and the width "
+ "of the rectangle: ");
length = console.nextDouble();
width = console.nextDouble();
System.out.println();
System.out.printf("Volume = %.2f%n",
cylinder(radius, height));
break;
default:
System.out.println("Invalid choice!");
}
switch (choice)
}
System.out.println("To run the program enter: ");
System.out.println("2: To find the area of a circle.");
System.out.println("1: To find the area of a rectangle.");
System.out.println("3: To find the volume of a cylinder.");
System.out.println("-1: To terminate the program.");
choice = console.nextInt();
System.out.println();
}
```

```java
public static double rectangle(double l, double w)
{
return l * w;
}

public static double circle(double r)
{
return Math.PI * r * r;
}

public static double cylinder(double bR, double h)
{
return Math.PI * bR * bR * h;
}
}
```

- 6. Write a method, reverseDigit, that takes an integer as a parameter and returns the number with its digits reversed. For example, the value of reverseDigit(12345) is 54321. Also, write a program to test your method.

- 7. Modify the RollDice program, Example 7-3, so that it allows the user to enter the desired sum of the numbers to be rolled. Also allow the user to call the rollDice method as many times as the user desires.

- 8. Write a program to test the method isPalindrome discussed in Example 7-4.

- 9. The following formula gives the distance between two points (x1, y1) and (x2, y2) in the Cartesian plane:

\(\sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}\)

Given the center and a point on a circle, you can use this formula to find the radius of the circle. Write a program that prompts the user to enter the center and a point on the circle. The program should then output the circle's radius, diameter, circumference, and area. Your program must have at least the following methods:

  - a. distance: This method takes as its parameters four numbers that represent two points in the plane and returns the distance between them.
  - b. radius: This method takes as its parameters four numbers that represent the center and a point on the circle, calls the method distance to find the radius of the circle, and returns the circle's radius.
  - c. circumference: This method takes as its parameter a number that represents the radius of the circle and returns the circle's circumference. (If r is radius, the circumference is 2πr.)
  - d. area: This method takes as its parameter a number that represents the radius of the circle and returns the circle's area. (If r is the radius, the area is πr^2.)
  - e. Assume that π = 3.1416.

- 10. Rewrite the program in Programming Exercise 15 from Chapter 4 (cell phone) so that it uses the following methods to calculate the billing amount. (In this programming exercise, do not output the number of minutes during which the service is used.)

  - a. regularBill: This method calculates and returns the billing amount for regular service.
  - b. premiumBill: This method calculates and returns the billing amount for premium service.

- 11. A nonnegative integer is called a palindrome if it reads forward and backward in the same way. For example, the numbers 5, 121, 3443, and 123454321 are palindromes. Write a method that takes as input a nonnegative integer and returns true if the number is a palindrome; otherwise, it returns false. (When determining whether the number is a palindrome, do not convert the number into a string.) Also write a program to test your method.

- 12. Programming Exercise 7 (Chapter 5) asks you to write a program that determines whether a positive integer is a prime number. Redo this programming exercise by writing a method that takes as input a positive integer and returns true if the number is a prime number; otherwise, it returns false.

- 13. Write a program that determines whether a positive integer is a prime number. If the number is a prime number, then the program also outputs whether the number is a palindrome. Use the methods developed in Programming Exercises 11 and 12 of this chapter.

- 14. A prime number whose reversal is also a prime is called emirp. For example 11, 13, 79, and 359 are emirps. Write a program that outputs the first 100 emirps. Your program must contain a method that returns true if a number is prime; false otherwise; and another method that returns the reversal of a positive number. Your program should also prompt the user to enter a positive integer and then should output whether the positive integer is an emirp.

- 15. Write a program that takes as input five numbers and outputs the mean (average) and standard deviation of the numbers. If the numbers are x1, x2, x3, x4, and x5, then the mean is x = (x1 + x2 + x3 + x4 + x5) / 5 and the standard deviation is:

  s = \sqrt{\frac{(x_1 - x)^2 + (x_2 - x)^2 + (x_3 - x)^2 + (x_4 - x)^2 + (x_5 - x)^2}{5}}

  Your program must contain at least the following method: A method that calculates and returns the mean and a method that calculates the standard deviation.

- 16. You are given a file consisting of students' names in the following form: lastName firstName middleName. (Note that a student may not have a middle name.) Write a program that converts each name to the following form: firstName middleName lastName. Your program must read each student's entire name in an object and must consist of a method that takes as input a string, consisting of a student's name, and returns the string consisting of the altered name. Use the string method index to find the index of , , the method length to find the length of the string, and the method substring to extract the firstName, middleName, and lastName. (String methods are described in Chapter 3.)

- 17. When you borrow money to buy a house, a car, or for some other purpose, then you typically repay it by making periodic payments. Suppose that the loan amount is L, r is the interest rate per year, m is the number of payments in a year, and the loan is for t years. Suppose that i = (r / m) and r is in decimal. Then the periodic payment is:

  R = \frac{L_i}{1 - (1 + i)^{-mt}}

  You can also calculate the unpaid loan balance after making certain payments. For example, the unpaid balance after making $k$ payments is:

  $$L' = R \left[ \frac{1 - (1+i)^{-(mt-k)}}{i} \right],$$

  where $R$ is the periodic payment. (Note that if the payments are monthly, then $m = 12$.)

- 18. During the tax season, every Friday, J&J accounting firm provides assistance to people who prepare their own tax returns. Their charges are as follows:

  - a. If a person has low income (<= 25,000) and the consulting time is less than or equal to 30 minutes, there are no charges; otherwise the service charges are 40% of the regular hourly rate for the time over 30 minutes.
  - b. For others, if the consulting time is less than or equal to 20 minutes, there are no service charges; otherwise, service charges are 70% of the regular hourly rate for the time over 20 minutes.

  (For example, suppose that a person has low income, spent 1 hour and 15 minutes, and the hourly rate is $70.00. Then the billing amount is 70.00 x 0.40 x (45 / 60) = $21.00.)

  Write a program that prompt the user to enter the hourly rate, the total consulting time, and if the person has low income. The program should output the billing amount. Your program must contain a method that takes as input the hourly rate, the total consulting time, and a value indicating if the person has low income. The method should return the billing amount. Your program may prompt the user to enter the consulting time in minutes.

- 19. The cost to become a member of a fitness center is as follows: (a) the Senior citizens discount is 30%; (b) if the membership is bought and paid for 12 or more months in advance, the discount is 15%; or (c) if more than 5 personal training sessions are purchased, the discount on each session is 20%.

  Write a menu driven program that determines the cost of a new membership. Your program must contain a method that displays the general information about the fitness center and its charges, a method to get all the necessary information to determine the membership cost, and a method to determine the membership cost. Use appropriate parameters to pass information in and out of a method.

- 20. Write a program that outputs inflation rates for two successive years and whether the inflation rates are increasing or decreasing. Ask the user to input the current price of an item and its price one year and two years ago. To calculate the inflation rate for a year, subtract the price of the item for that year from the price of the item one year ago and then divide the result by the price a year ago. Your program must contain a method to calculate the results. Use appropriate parameters to pass the information in and out of the method. Do not use any global variables.
