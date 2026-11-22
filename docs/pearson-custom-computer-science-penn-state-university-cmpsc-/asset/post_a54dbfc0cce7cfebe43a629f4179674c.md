
11. Write a multiple assignment statement that can be used instead of the following group of assignment statements:

```
east = 1;
west = 1;
north = 1;
south = 1;
```

12. Write a cout statement so the variable divSales is displayed in a field of 8 spaces, in fixed point notation, with a precision of 2 decimal places. The decimal point should always be displayed.

13. Write a cout statement so the variable totalAge is displayed in a field of 12 spaces, in fixed point notation, with a precision of 4 decimal places.

14. Write a cout statement so the variable population is displayed in a field of 12 spaces, left-justified, with a precision of 8 decimal places. The decimal point should always be displayed.

## Fill-In-the-Blank

- 15. The ______ library function returns the cosine of an angle.
- 16. The ______ library function returns the sine of an angle.
- 17. The ______ library function returns the tangent of an angle.
- 18. The ______ library function returns the exponential function of a number.
- 19. The ______ library function returns the remainder of a floating point division.
- 20. The ______ library function returns the natural logarithm of a number.
- 21. The ______ library function returns the base-10 logarithm of a number.
- 22. The ______ library function returns the value of a number raised to a power.
- 23. The ______ library function returns the square root of a number.
- 24. The ______ file must be included in a program that uses the mathematical functions.

## Algorithm Workbench

25. A retail store grants its customers a maximum amount of credit. Each customer's available credit is his or her maximum amount of credit minus the amount of credit used. Write a pseudocode algorithm for a program that asks for a customer's maximum amount of credit and amount of credit used. The program should then display the customer's available credit. After you write the pseudocode algorithm, convert it to a complete C++ program.

26. Write a pseudocode algorithm for a program that calculates the total of a retail sale. The program should ask for the amount of the sale and the sales tax rate. The sales tax rate should be entered as a floating-point number. For example, if the sales tax rate is 6 percent, the user should enter 0.06. The program should display the amount of sales tax and the total of the sale. After you write the pseudocode algorithm, convert it to a complete C++ program.

27. Write a pseudocode algorithm for a program that asks the user to enter a golfer's score for three games of golf, and then displays the average of the three scores. After you write the pseudocode algorithm, convert it to a complete C++ program.

## Find the Errors

Each of the following programs has some errors. Locate as many as you can.

```
#include <iostream>
using namespace std;
int main ()
{
    double number1, number2, sum;

    cout << "Enter a number: ";
    cin << number1;
    cout << "Enter another number: ";
    cin << number2;
    number1 + number2 = sum;
    cout << "The sum of the two numbers is " << sum
    return 0;
}
```

```
#include <iostream>
using namespace std;
int main()
{
    int number1, number2;
    float quotient;
    cout << "Enter two numbers and I will divide\n";
    cout << "them for you.\n";
    cin >> number1, number2;
    quotient = static_cast<float>(number1) / number2;
    cout << quotient
    return 0;
}
```

```
#include <iostream>
using namespace std;
int main()
{
    const int number1, number2, product;

    cout << "Enter two numbers and I will multiply\n";
    cout << "them for you.\n";
    cin >> number1 >> number2;
    product = number1 * number2;
    cout << product << number2;
    return 0;
}
```

```
#include <iostream>
using namespace std;
int main()
{
    int number1, number2;
    cout << "Enter two numbers and I will multiply\n";
    cout << "them by 50 for you.\n";
    cin >> number1 >> number2;
    number1 == 50;
    number2 == 50;
    cout << number1 << " - " << number2;
    return 0;
}
```

```
#include <iostream>
using namespace std;
int main()
{
    double number, half;
    cout << "Enter a number and I will divide it\n";
    cout << "in half for you.\n";
    cin >> number;
    half = number / 2;
    cout << fixed << showpoint << half << endl;
    return 0;
}
```

```
#include <iostream>
using namespace std;
int main()
{
    char name, go;
    cout << "Enter your name: ";
    getline >> name;
    cout << "Hi " << name << endl;
    return 0;
}
```

## Predict the Output

What will each of the following programs display? (Some should be hand traced and require a calculator.)

```
34. (Assume the user enters 38700. Use a calculator.)
#include <iostream>
using namespace std;
int main()
{
 double salary, monthly;
 cout << "What is your annual salary? ";
 cin >> salary;
 monthly = static_cast<int>(salary) / 12;
 cout << "Your monthly wages are " << monthly << endl;
 return 0;
}
```

```
35. #include <iostream>
using namespace std;
int main()
{
 long x, y, z;
 x = y = z = 4;
 x += 2;
 y -= 1;
 z *= 3;
 cout << x << " " << y << " " << z << endl;
 return 0;
}
```

```
36. (Assume the user enters George Washington.)
#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

int main()
{
 string userInput;
 cout << "What is your name? ";
 getline(cin, userInput);
 cout << "Hello " << userInput << endl;
 return 0;
}
```

```
37. (Assume the user enters 36720152. Use a calculator.)
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
 long seconds;
 double minutes, hours, days, months, years;

 cout << " Enter the number of seconds that have\n";
 cout << " elapsed since some time in the past and\n";
 cout << " I will tell you how many minutes, hours,\n";
 cout << " days, months, and years have passed: ";
 cin >> seconds;
 minutes = seconds / 60;
 hours = minutes / 60;
 days = hours / 24;
 years = days / 365;
 months = years * 12;
 cout << setprecision(4) << fixed << showpoint << right;
 cout << "Minutes: " << setw(6) << minutes << endl;
 cout << "Hours: " << setw(6) << hours << endl;
 cout << "Days: " << setw(6) << days << endl;
 cout << "Months: " << setw(6) << months << endl;
 cout << "Years: " << setw(6) << years << endl;
 return 0;
}
```

## Programming Challenges

Visit www.myprogramminglab.com to complete many of these Programming Challenges online and get instant feedback.

- 1. Miles per Gallon
- Write a program that calculates a car’s gas mileage. The program should ask the user to enter the number of gallons of gas the car can hold and the number of miles it can be driven on a full tank. It should then display the number of miles that may be driven per gallon of gas.

![](img/ea048bc65e8ee21d98a0fbb890f80641_148_0.png)

- 2. Stadium Seating
- There are three seating categories at a stadium. For a softball game, Class A seats cost $15, Class B seats cost $12, and Class C seats cost $9. Write a program that asks how many tickets for each class of seats were sold, then displays the amount of income generated from ticket sales. Format your dollar amount in fixed-point notation, with two decimal places of precision, and be sure the decimal point is always displayed.

- 3. Test Average
- Write a program that asks for five test scores. The program should calculate the average test score and display it. The number displayed should be formatted in fixed-point notation, with one decimal point of precision.

- 4. Average Rainfall
- Write a program that calculates the average rainfall for three months. The program should ask the user to enter the name of each month, such as June or July, and the amount of rain (in inches) that fell each month. The program should display a message similar to the following:
- The average rainfall for June, July, and August is 6.72 inches.

- 5. Male and Female Percentages
- Write a program that asks the user for the number of males and the number of females registered in a class. The program should display the percentage of males and females in the class.
- Hint: Suppose there are 8 males and 12 females in a class. There are 20 students in the class. The percentage of males can be calculated as 8 ÷ 20 = 0.4, or 40%. The percentage of females can be calculated as 12 ÷ 20 = 0.6, or 60%.
