
59. ```cpp
// This program divides a user-supplied number by another
// user-supplied number. It checks for division by zero.
#include <iostream>
using namespace std;

int main()
{
   double num1, num2, quotient;

   cout << "Enter a number: ";
   cin >> num1;
   cout << "Enter another number: ";
   cin >> num2;

   if (num2 == 0)
   {
      cout << "Division by zero is not possible.\n";
      cout << "Please run the program again ";
      cout << "and enter a number besides zero.\n";
   }
   else
   {
      quotient = num1 / num2;
      cout << "The quotient of " << num1 <<
      cout << " divided by " << num2 << " is ";
      cout << quotient << endl;
   }
   return 0;
}
```

60. ```cpp
// This program uses an if/else if statement to assign a
// letter grade (A, B, C, D, or F) to a numeric test score.
#include <iostream>
using namespace std;

int main()
{
   int testScore;

   cout << "Enter your test score and I will tell you\n";
   cout << "the letter grade you earned: ";
   cin >> testScore;

   if (testScore < 60)
      cout << "Your grade is F.\n";
   else if (testScore < 70)
      cout << "Your grade is D.\n";
   else if (testScore < 80)
      cout << "Your grade is C.\n";
   else if (testScore < 90)
      cout << "Your grade is B.\n";
   else
      cout << "That is not a valid score.\n";
   else if (testScore <= 100)
      cout << "Your grade is A.\n";

   return 0;
}
```

```cpp
// This program uses a switch-case statement to assign a
// letter grade (A, B, C, D, or F) to a numeric test score.
#include <iostream>
using namespace std;

int main()
{
   double testScore;

   cout << "Enter your test score and I will tell you\n";
   cout << "the letter grade you earned: ";
   cin >> testScore;

   switch (testScore)
   {
      case (testScore < 60.0):
         cout << "Your grade is F.\n";
         break;
      case (testScore < 70.0):
         cout << "Your grade is D.\n";
         break;
      case (testScore < 80.0):
         cout << "Your grade is C.\n";
         break;
      case (testScore < 90.0):
         cout << "Your grade is B.\n";
         break;
      case (testScore <= 100.0):
         cout << "Your grade is A.\n";
         break;

      default:
         cout << "That score isn't valid\n";
   }
   return 0;
}
```

62. The following statement should determine if x is not greater than 20. What is wrong with it?
if (x > 20)

63. The following statement should determine if count is within the range of 0 through 100. What is wrong with it?
if (count >= 0 || count <= 100)

64. The following statement should determine if count is outside the range of 0 through 100. What is wrong with it?
if (count < 0 && count > 100)

65. The following statement should assign 0 to z if a is less than 10, otherwise it should assign 7 to z. What is wrong with it?
z = (a < 10) ? 0 : 7;

## Programming Challenges

Visit www.myprogramminglab.com to complete many of these Programming Challenges online and get instant feedback.

### 1. Minimum/Maximum

Write a program that asks the user to enter two numbers. The program should use the conditional operator to determine which number is the smaller and which is the larger.

### 2. Roman Numeral Converter

Write a program that asks the user to enter a number within the range of 1 through 10. Use a switch statement to display the Roman numeral version of that number.

Input Validation: Do not accept a number less than 1 or greater than 10.

### 3. Magic Dates

The date June 10, 1960 is special because when we write it in the following format, the month times the day equals the year.

6/10/60

Write a program that asks the user to enter a month (in numeric form), a day, and a two-digit year. The program should then determine whether the month times the day is equal to the year. If so, it should display a message saying the date is magic. Otherwise it should display a message saying the date is not magic.

### 4. Areas of Rectangles

The area of a rectangle is the rectangle's length times its width. Write a program that asks for the length and width of two rectangles. The program should tell the user which rectangle has the greater area, or if the areas are the same.

### 5. Body Mass Index

Write a program that calculates and displays a person's body mass index (BMI). The BMI is often used to determine whether a person with a sedentary lifestyle is overweight or underweight for his or her height. A person's BMI is calculated with the following formula:

BMI = weight x 703 / height^2

where weight is measured in pounds and height is measured in inches. The program should display a message indicating whether the person has optimal weight, is underweight, or is overweight. A sedentary person's weight is considered to be optimal if his or her BMI is between 18.5 and 25. If the BMI is less than 18.5, the person is considered to be underweight. If the BMI value is greater than 25, the person is considered to be overweight.

### 6. Mass and Weight

Scientists measure an object's mass in kilograms and its weight in newtons. If you know the amount of mass that an object has, you can calculate its weight, in newtons, with the following formula:

Weight = mass x 9.8

Write a program that asks the user to enter an object's mass, and then calculates and displays its weight. If the object weighs more than 1,000 newtons, display a message indicating that it is too heavy. If the object weighs less than 10 newtons, display a message indicating that the object is too light.

### 7. Time Calculator

Write a program that asks the user to enter a number of seconds.

- There are 60 seconds in a minute. If the number of seconds entered by the user is greater than or equal to 60, the program should display the number of minutes in that many seconds.
- There are 3,600 seconds in an hour. If the number of seconds entered by the user is greater than or equal to 3,600, the program should display the number of hours in that many seconds.
- There are 86,400 seconds in a day. If the number of seconds entered by the user is greater than or equal to 86,400, the program should display the number of days in that many seconds.

Solving the Time Calculator Problem

### 8. Color Mixer

The colors red, blue, and yellow are known as the primary colors because they cannot be made by mixing other colors. When you mix two primary colors, you get a secondary color, as shown here:

When you mix red and blue, you get purple.

When you mix red and yellow, you get orange.

When you mix blue and yellow, you get green.

Write a program that prompts the user to enter the names of two primary colors to mix. If the user enters anything other than “red,” “blue,” or “yellow,” the program should display an error message. Otherwise, the program should display the name of the secondary color that results by mixing two primary colors.

### 9. Change for a Dollar Game

Create a change-counting game that gets the user to enter the number of coins required to make exactly one dollar. The program should ask the user to enter the number of pennies, nickels, dimes, and quarters. If the total value of the coins entered is equal to one dollar, the program should congratulate the user for winning the game. Otherwise, the program should display a message indicating whether the amount entered was more than or less than one dollar.

### 10. Days in a Month

Write a program that asks the user to enter the month (letting the user enter an integer in the range of 1 through 12) and the year. The program should then display the number of days in that month. Use the following criteria to identify leap years:

- 1. Determine whether the year is divisible by 100. If it is, then it is a leap year if and only if it is divisible by 400. For example, 2000 is a leap year but 2100 is not.
- 2. If the year is not divisible by 100, then it is a leap year if and only if it is divisible by 4.
- 3. For example, 2008 is a leap year but 2009 is not.

Here is a sample run of the program:

```
Enter a month (1–12): 2 [Enter]
Enter a year: 2008 [Enter]
29 days
```
