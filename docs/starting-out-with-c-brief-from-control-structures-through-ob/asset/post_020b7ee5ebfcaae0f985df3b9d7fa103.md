
```
cin >> num2;
if (num2 == 0)
    cout << "Division by zero is not possible.\n";
    cout << "Please run the program again ";
    cout << "and enter a number besides zero.\n";
else
    quotient = num1 / num2;
    cout << "The quotient of " << num1 << " divided by " << num2 << " is ";
    cout << quotient << endl;
    return 0;
}
```

```
60. // This program uses an if/else if statement to assign a
// letter grade (A, B, C, D, or F) to a numeric test score.
#include <iostream>
#include <iomanip>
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
    else if (testScore < 100)
        cout << "Your grade is A.\n";
    return 0;
}
```

```
61. // This program tests two strings for equality.
#include <iostream>
using namespace std;

int main()
{
    const int SIZE = 40;
    char string1[SIZE], string2[SIZE];

    cout << "Enter a string: ";
    cin.getline(string1, 80);
    cout << "Enter another string: ";
    cin.getline(string2, 80);
    if (string1 == string2)
        cout << "The strings are the same.\n";
    else
        cout << "The strings are not the same.\n";
    return 0;
}
```

```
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

63. The following statement should determine if x is not greater than 20. What is wrong with it?
if (x > 20)

64. The following statement should determine if count is within the range of 0 through 100. What is wrong with it?
if (count >= 0 || count <= 100)

65. The following statement should determine if count is outside the range of 0 through 100. What is wrong with it?
if (count < 0 && count > 100)

66. The following statement should assign 0 to z if a is less than 10, otherwise it should assign 7 to z. What is wrong with it?
z = (a < 10) ? 0 : 7;

## Programming Challenges

### 1. Minimum/Maximum

Write a program that asks the user to enter two numbers. The program should use the conditional operator to determine which number is the smaller and which is the larger.

### 2. Roman Numeral Converter

Write a program that asks the user to enter a number within the range of 1 through 10. Use a switch statement to display the Roman numeral version of that number.

Input Validation: Do not accept a number less than 1 or greater than 10.

### 3. Magic Dates

The date June 10, 1960 is special because when we write it in the following format, the month times the day equals the year.

```
6/10/60
```

Write a program that asks the user to enter a month (in numeric form), a day, and a two-digit year. The program should then determine whether the month times the day is equal to the year. If so, it should display a message saying the date is magic. Otherwise it should display a message saying the date is not magic.

### 4. Areas of Rectangles

The area of a rectangle is the rectangle's length times its width. Write a program that asks for the length and width of two rectangles. The program should tell the user which rectangle has the greater area, or if the areas are the same.

### 5. Body Mass Index

Write a program that calculates and displays a person's body mass index (BMI). The BMI is often used to determine whether a person with a sedentary lifestyle is overweight or underweight for his or her height. A person's BMI is calculated with the following formula:

```
BMI = weight x 703 / height^2
```

where weight is measured in pounds and height is measured in inches. The program should display a message indicating whether the person has optimal weight, is underweight, or is overweight. A sedentary person's weight is considered to be optimal if his or her BMI is between 18.5 and 25. If the BMI is less than 18.5, the person is considered to be underweight. If the BMI value is greater than 25, the person is considered to be overweight.

### 6. Mass and Weight

Scientists measure an object's mass in kilograms and its weight in newtons. If you know the amount of mass that an object has, you can calculate its weight, in newtons, with the following formula:

```
Weight = mass x 9.8
```

Write a program that asks the user to enter an object’s mass, and then calculates and displays its weight. If the object weighs more than 1,000 newtons, display a message indicating that it is too heavy. If the object weighs less than 10 newtons, display a message indicating that the object is too light.

### 7. Time Calculator

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_260_0.png)

Write a program that asks the user to enter a number of seconds.

- There are 60 seconds in a minute. If the number of seconds entered by the user is greater than or equal to 60, the program should display the number of minutes in that many seconds.
- There are 3,600 seconds in an hour. If the number of seconds entered by the user is greater than or equal to 3,600, the program should display the number of hours in that many seconds.
- There are 86,400 seconds in a day. If the number of seconds entered by the user is greater than or equal to 86,400, the program should display the number of days in that many seconds.

### 8. Sorted Names

Write a program that asks the user to enter three names, and then displays the names sorted in alphabetical order. Assume that none of the names are the same. For example, if the user entered “Charlie,” “Leslie,” and “Andy,” the program would display:

```
Andy
Charlie
Leslie
```

### 9. Math Tutor

This is a modification of Programming Challenge 15 from Chapter 3. Write a program that can be used as a math tutor for a young student. The program should display two random numbers that are to be added, such as:

```
247
+ 129
```

The program should wait for the student to enter the answer. If the answer is correct, a message of congratulations should be printed. If the answer is incorrect, a message should be printed showing the correct answer.

### 10. Software Sales

A software company sells a package that retails for $99. Quantity discounts are given according to the following table.

| Quantity | Discount |
|---|---|
| 10–19 | 20% |
| 20–49 | 30% |
| 50–99 | 40% |
| 100 or more | 50% |

Write a program that asks for the number of units sold and computes the total cost of the purchase.

*Input Validation: Make sure the number of units is greater than 0.*

### 11. Book Club Points

Serendipity Booksellers has a book club that awards points to its customers based on the number of books purchased each month. The points are awarded as follows:

- If a customer purchases 0 books, he or she earns 0 points.
- If a customer purchases 1 book, he or she earns 5 points.
- If a customer purchases 2 books, he or she earns 15 points.
- If a customer purchases 3 books, he or she earns 30 points.
- If a customer purchases 4 or more books, he or she earns 60 points.

Write a program that asks the user to enter the number of books that he or she has purchased this month and then displays the number of points awarded.

### 12. Bank Charges

A bank charges $10 per month plus the following check fees for a commercial checking account:

- $.10 each for fewer than 20 checks
- $.08 each for 20–39 checks
- $.06 each for 40–59 checks
- $.04 each for 60 or more checks

The bank also charges an extra $15 if the balance of the account falls below $400 (before any check fees are applied). Write a program that asks for the beginning balance and the number of checks written. Compute and display the bank's service fees for the month.

*Input Validation: Do not accept a negative value for the number of checks written. If a negative value is given for the beginning balance, display an urgent message indicating that the account is overdrawn.*

### 13. Shipping Charges

The Fast Freight Shipping Company charges the following rates:

| Weight of Package (in Kilograms) | Rate per 500 Miles Shipped |
|---|---|
| 2 Kg or less | $1.10 |
| Over 2 Kg but not more than 6 kg | $2.20 |
| Over 6 Kg but not more than 10 kg | $3.70 |
| Over 10 Kg but not more than 20 kg | $4.80 |

Write a program that asks for the weight of the package and the distance it is to be shipped, and then displays the charges.

*Input Validation: Do not accept values of 0 or less for the weight of the package. Do not accept weights of more than 20 Kg (this is the maximum weight the company will ship). Do not accept distances of less than 10 miles or more than 3,000 miles. These are the company's minimum and maximum shipping distances.*
