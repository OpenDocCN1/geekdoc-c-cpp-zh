
- c. **circumference**: This function takes as its parameter a number that represents the radius of the circle and returns the circle’s circumference. (If $r$ is the radius, the circumference is $2\pi r$.)

- d. **area**: This function takes as its parameter a number that represents the radius of the circle and returns the circle’s area. (If $r$ is the radius, the area is $\pi r^2$.)

Assume that $\pi = 3.1416$.

- 9. Rewrite the program in Programming Exercise 14 of Chapter 4 (cell phone company) so that it uses the following functions to calculate the billing amount. (In this programming exercise, do not output the number of minutes during which the service is used.)
  - a. **regularBill**: This function calculates and returns the billing amount for regular service.
  - b. **premiumBill**: This function calculates and returns the billing amount for premium service.

- 10. Write a program that takes as input five numbers and outputs the mean (average) and standard deviation of the numbers. If the numbers are $x_1, x_2, x_3, x_4$, and $x_5$, then the mean is $x = (x_1 + x_2 + x_3 + x_4 + x_5)/5$ and the standard deviation is:

\( s = \sqrt{\frac{(x_1 - x)^2 + (x_2 - x)^2 + (x_3 - x)^2 + (x_4 - x)^2 + (x_5 - x)^2}{5}} \)

Your program must contain at least the following functions: a function that calculates and returns the mean and a function that calculates the standard deviation.

- 11. When you borrow money to buy a house, a car, or for some other purposes, then you typically repay it by making periodic payments. Suppose that the loan amount is $L$, $r$ is the interest rate per year, $m$ is the number of payments in a year, and the loan is for $t$ years. Suppose that $i = (r / m)$ and $r$ is in decimal. Then the periodic payment is:

\( R = \frac{Li}{1 - (1 + i)^{-mt}} \)

You can also calculate the unpaid loan balance after making certain payments. For example, the unpaid balance after making $k$ payments is:

\( L' = R \left[ \frac{1 - (1 + i)^{-(mt - k)}}{i} \right] \)

where $R$ is the periodic payment. (Note that if the payments are monthly, then $m = 12$.)

Write a program that prompts the user to input the values of L, r, t, m, and k. The program then outputs the appropriate values. Your program must contain at least two functions, with appropriate parameters, to calculate the periodic payments and the unpaid balance after certain payments. Make the program menu driven and use a loop so that the user can repeat the program for different values.

- 12. During the tax season, every Friday, the J&K accounting firm provides assistance to people who prepare their own tax returns. Their charges are as follows:
  - a. If a person has low income (<= 25,000) and the consulting time is less than or equal to 30 minutes, there are no charges; otherwise, the service charges are 40% of the regular hourly rate for the time over 30 minutes.
  - b. For others, if the consulting time is less than or equal to 20 minutes, there are no service charges; otherwise, service charges are 70% of the regular hourly rate for the time over 20 minutes.

(For example, suppose that a person has low income and spend 1 hour and 15 minutes, and the hourly rate is $70.00. Then the billing amount is 70.00 x 0.40 x (45 / 60) = $21.00.)

Write a program that prompts the user to enter the hourly rate, the total consulting time, and whether the person has low income. The program should output the billing amount. Your program must contain a function that takes as input the hourly rate, the total consulting time, and a value indicating whether the person is low income. The function should return the billing amount. Your program may prompt the user to enter the consulting time in minutes.

- 13. During winter when it is very cold, typically, everyone would like to know the windchill factor, especially, before going out. Meteorologists use the following formula to compute the windchill factor, W:

W = 35.74 + 0.6215 * T - 35.75 * V ^ 0.16 + 0.4275 * T * V ^ 0.16,

where V is the wind speed in miles per hour and T is the temperature in degrees Fahrenheit. Write a program that prompts the user to input the wind speed, in miles per hour, and the temperature in degrees Fahrenheit. The program then outputs the windchill factor. Your program must contain at least two functions: one to get the user input and the other to determine the windchill factor.

- 14. Consider the definition of the function main:

```
int main()
{
    int x, y;
    char z;
    double rate, hours;
    double amount;
    .
    .
    .
}
```

The variables x, y, z, rate, and hours referred to in items a through f below are the variables of the function main. Each of the functions described must have the appropriate parameters to access these variables. Write the following definitions:
  - a. Write the definition of the function initialize that initializes x and y to 0 and z to the blank character.
  - b. Write the definition of the function getHoursRate that prompts the user to input the hours worked and rate per hour to initialize the variables hours and rate of the function main.
  - c. Write the definition of the value-returning function paycheck that calculates and returns the amount to be paid to an employee based on the hours worked and rate per hour. The hours worked and rate per hour are stored in the variables hours and rate, respectively, of the function main. The formula for calculating the amount to be paid is as follows: For the first 40 hours, the rate is the given rate; for hours over 40, the rate is 1.5 times the given rate.
  - d. Write the definition of the function printCheck that prints the hours worked, rate per hour, and the salary.
  - e. Write the definition of the function funcOne that prompts the user to input a number. The function then changes the value of x by assigning the value of the expression 2 times the (old) value of x plus the value of y minus the value entered by the user.
  - f. Write the definition of the function nextChar that sets the value of z to the next character stored in z.
  - g. Write the definition of a function main that tests each of these functions.

- 15. Consider the following C++ code:

```
#include <iostream>
#include <cmath>
#include <iomanip>

using namespace std;

void func1();
void func2(/*formal parameters*/);

int main()
{
   int num1, num2;
   double num3;

   int choice;

   cout << fixed << showpoint << setprecision(2);
```

```
do
{
    func1();
    cin >> choice;
    cout << endl;

    if (choice == 1)
    {
        func2(num1, num2, num3);
        cout << num1 << ", " << num2 << ", " << num3 << endl;
    }
} while (choice != 99);

return 0;
}
```

```
void func1()
{
    cout << "To run the program, enter 1." << endl;
    cout << "To exit the program, enter 99." << endl;
    cout << "Enter 1 or 99: ";
}
```

```
void func2(/*formal parameters*/)
{
    //Write the body of func2.
}
```

The function func2 has three parameters of type int, int, and double, say a, b, and c, respectively. Write the definition of func2 so that its action is as follows:
  - a. Prompt the user to input two integers and store the numbers in a and b, respectively.
  - b. If both of the numbers are nonzero:
    - i. If a >= b, the value assigned to c is a to the power b, that is, a^b.
    - ii. If a < b, the value assigned to c is b to the power a, that is, b^a.
  - c. If a is nonzero and b is zero, the value assigned to c is the square root of the absolute value of a.
  - d. If b is nonzero and a is zero, the value assigned to c is the square root of the absolute value of b.
  - e. Otherwise, the value assigned to c is 0.

The values of a, b, and c are passed back to the calling environment.

After completing the definition of the func2 and writing its function prototype, test run your program.

- 16. The statements in the following program are not in the correct order. Rearrange the statements so that the program outputs the total time an employee spent on the job each day. The program asks the user to enter the employee’s name, the arrival time (arrival hour, arrival minute, AM or PM), and departure time (departure hour, departure minute, AM or PM). The program also allows the user to run the program as long as the user wishes. After rearranging the statements, your program must be properly indented.

```
#include <iostream>
#include <string>

using namespace std;

int main()
{
    string employeeName;
    int arrivalHr;

    int departureHr;
    int departureMin;
    bool departureAM;

    char response;
    char discard;
    char isAM;

    cout << "This program calculates the total time spent by an "
         << "employee on the job." << endl;
    cout << "To run the program, enter (y/Y): ";
    cin >> response;
    cout << endl;
    cin.get(discard);

    while (response == 'y' || response == 'Y')
    {
        cout << "Enter employee's name: ";
        getline(cin, employeeName);
        cout << endl;

        if (isAM == 'y' || isAM == 'Y')
            arrivalAM = true;
        else
            arrivalAM = false;

        cout << "Enter departure hour: ";
        cin >> departureHr;
        cout << endl;
        cout << "Enter departure minute: ";
        cin >> departureMin;
        cout << endl;
        cout << "Enter (y/Y) if departure is before 12:00PM: ";
        cin >> isAM;
        cout << endl;
    }
}
```
