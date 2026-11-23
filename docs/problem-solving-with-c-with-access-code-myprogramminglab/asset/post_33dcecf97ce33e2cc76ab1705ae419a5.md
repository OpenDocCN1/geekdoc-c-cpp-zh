
- 13. cout << endl << "\t";

```cpp
#include <iostream>
using namespace std;
int main()
{
   double one(1.0), two(1.414), three(1.732),
   four(2.0), five(2.236);
   cout << "\t\n\\Square Root\n";
   cout << "\t1" << one << endl
   << "\t2" << two << endl
   << "\t3" << three << endl
   << "\t4" << four << endl
   << "\t5" << five << endl;
   return 0;
}
```

3 * x

3 * x + y

(x + y) / 7 Note that x + y / 7 is not correct.

(3 * x + y) / (z + 2)

- 16. bcb c

- 17. (1/3) * 3 is equal to 0

Since 1 and 3 are of type int, the / operator performs integer division, which discards the remainder, so the value of 1/3 is 0, not 0.3333. This makes the value of the entire expression 0 * 3, which of course is 0.

```cpp
#include <iostream>
using namespace std;
int main()
{
   int number1, number2;
   cout << "Enter two whole numbers: ";
   cin >> number1 >> number2;
   cout << number1 << " divided by " << number2
   << " equals " << (number1/number2) << endl
   << "with a remainder of " << (number1%number2)
   << endl;
   return 0;
}
```

- 19. a. 52.0

- b. 9/5 has int value 1; since numerator and denominator are both int, integer division is done; the fractional part is discarded.

f = (9.0 / 5) * c + 32.0;

or this

f = 1.8 * c + 32.0;

- 20. 030406
The strings are concatenated with the + operator.

- 21. if (score > 100)
    cout << "High";
else
    cout << "Low";

You may want to add \n to the end of these quoted strings depending on the other details of the program.

- 22. if(savings >= expenses)
{
    savings = savings - expenses;
    expenses = 0;
    cout << "Solvent";
}
else
{
    cout << "Bankrupt";
}

You may want to add \n to the end of these quoted strings depending on the other details of the program.

- 23. if ( (exam >= 60) && (programs_done >= 10) )
    cout << "Passed";
else
    cout << "Failed";

You may want to add \n to the end of these quoted strings depending on the other details of the program.

- 24. if ( (temperature >= 100) || (pressure >= 200) )
    cout << "Warning";
else
    cout << "OK";

You may want to add \n to the end of these quoted strings depending on the other details of the program.

- 25. (x < -1) || (x > 2)

(1 < x) && (x < 3)

- a. 0 is false. In the section on type compatibility, it is noted that the `int` value 0 converts to `false`.
- b. 1 is true. In the section on type compatibility, it is noted that a nonzero `int` value converts to `true`.
- c. -1 is true. In the section on type compatibility, it is noted that a nonzero `int` value converts to `true`.

- 10
- 7
- 4
- 1

There would be no output, since the Boolean expression `(x < 0)` is not satisfied and so the `while` statement ends without executing the loop body.

The output is exactly the same as it was for Self-Test Exercise 27.

The body of the loop is executed before the Boolean expression is checked, the Boolean expression is false, and so the output is -42

With a `do-while` statement the loop body is always executed at least once. With a `while` statement there can be conditions under which the loop body is not executed at all.

This is an infinite loop. The output would begin with the following and conceptually go on forever:
10
13
16
19
(Once the value of `x` becomes larger than the largest integer allowed on your computer, the program may stop or exhibit other strange behavior, but the loop is conceptually an infinite loop.)

```cpp
#include <iostream>
using namespace std;
int main()
{
 int n = 1;
 while (n <= 20)
 {
     cout << n << endl;
     ++n;
 }
 return 0;
}
```

- 35. if (x < 0)
{
    x = 7;
    cout << "x is now positive.";
}
else
{
    x = -7;
    cout << "x is now negative.";
}

- 36. The first line is a comment and is not executed. So the entire output is just the following line:
Self-Test Exercise

- 37. #include <iostream>
using namespace std;

int main()
{
    const double LITERS_PER_GALLON = 3.78533;
    double gallons, liters;

    cout << "Enter the number of gallons:\n";
    cin >> gallons;

    liters = gallons*LITERS_PER_GALLON;
    cout << "There are " << liters << " in "
    << gallons << " gallons.\n";

    return 0;
}

## PROGRAMMING PROJECTS

myprogramminglab Visit www.myprogramminglab.com to complete many of these Programming Projects online and get instant feedback.

- 1. A metric ton is 35,273.92 ounces. Write a program that will read the weight of a package of breakfast cereal in ounces and output the weight in metric tons as well as the number of boxes needed to yield 1 metric ton of cereal. Your program should allow the user to repeat this calculation as often as the user wishes.

- 2. A government research lab has concluded that an artificial sweetener commonly used in diet soda pop will cause death in laboratory mice. A friend of yours is desperate to lose weight but cannot give up soda pop. Your friend wants to know how much diet soda pop it is possible to drink without dying as a result. Write a program to supply the answer. The input to the program is the amount of artificial sweetener needed to kill a mouse, the weight of the mouse, and the weight of the dieter. To ensure the safety of your friend, be sure the program requests the weight at which the dieter will stop dieting, rather than the dieter's current weight. Assume that diet soda contains 1/10th of 1% artificial sweetener. Use a variable declaration with the modifier `const` to give a name to this fraction. You may want to express the percent as the `double` value 0.001. Your program should allow the calculation to be repeated as often as the user wishes.

- 3. Workers at a particular company have won a 7.6% pay increase retroactive for 6 months. Write a program that takes an employee's previous annual salary as input, and outputs the amount of retroactive pay due the employee, the new annual salary, and the new monthly salary. Use a variable declaration with the modifier `const` to express the pay increase. Your program should allow the calculation to be repeated as often as the user wishes.

- 4. Modify your program from Programming Project 3 so that it calculates the retroactive salary for a worker for any number of months, instead of just 6 months. The number of months is entered by the user.

- 5. Negotiating a consumer loan is not always straightforward. One form of loan is the discount installment loan, which works as follows. Suppose a loan has a face value of $1,000, the interest rate is 15%, and the duration is 18 months. The interest is computed by multiplying the face value of $1,000 by 0.15, to yield $150. That figure is then multiplied by the loan period of 1.5 years to yield $225 as the total interest owed. That amount is immediately deducted from the face value, leaving the consumer with only $775. Repayment is made in equal monthly installments based on the face value. So the monthly loan payment will be $1,000 divided by 18, which is $55.56. This method of calculation may not be too bad if the consumer needs $775 dollars, but the calculation is a bit more complicated if the consumer needs $1,000. Write a program that will take three inputs: the amount the consumer needs to receive, the interest rate, and the duration of the loan in months. The program should then calculate the face value required in order for the consumer to receive the amount needed. It should also calculate the monthly payment. Your program should allow the calculations to be repeated as often as the user wishes.

- 6. Write a program that determines whether a meeting room is in violation of fire law regulations regarding the maximum room capacity. The program will read in the maximum room capacity and the number of people attending the meeting. If the number of people is less than or equal to the maximum room capacity, the program announces that it is legal to hold the meeting and tells how many additional people may legally attend. If the number of people exceeds the maximum room capacity, the program announces that the meeting cannot be held as planned due to fire regulations and tells how many people must be excluded in order to meet the fire regulations. For a harder version, write your program so that it allows the calculation to be repeated as often as the user wishes. If this is a class exercise, ask your instructor whether you should do this harder version.

- 7. An employee is paid at a rate of $16.78 per hour for the first 40 hours worked in a week. Any hours over that are paid at the overtime rate of one-and-one-half times that. From the worker's gross pay, 6% is withheld for Social Security tax, 14% is withheld for federal income tax, 5% is withheld for state income tax, and $10 per week is withheld for union dues. If the worker has three or more dependents, then an additional $35 is withheld to cover the extra cost of health insurance beyond what the employer pays. Write a program that will read in the number of hours worked in a week and the number of dependents as input and will then output the worker's gross pay, each withholding amount, and the net take-home pay for the week. For a harder version, write your program so that it allows the calculation to be repeated as often as the user wishes. If this is a class exercise, ask your instructor whether you should do this harder version.

- 8. It is difficult to make a budget that spans several years, because prices are not stable. If your company needs 200 pencils per year, you cannot simply use this year's price as the cost of pencils 2 years from now. Because of inflation the cost is likely to be higher than it is today. Write a program to gauge the expected cost of an item in a specified number of years. The program asks for the cost of the item, the number of years from now that the item will be purchased, and the rate of inflation. The program then outputs the estimated cost of the item after the specified period. Have the user enter the inflation rate as a percentage, like 5.6 (percent). Your program should then convert the percent to a fraction, like 0.056, and should use a loop to estimate the price adjusted for inflation. (Hint: This is similar to computing interest on a charge card account, which was discussed in this chapter.)

- 9. You have just purchased a stereo system that cost $1,000 on the following credit plan: no down payment, an interest rate of 18% per year (and hence 1.5% per month), and monthly payments of $50. The monthly payment of $50 is used to pay the interest and whatever is left is used to pay part of the remaining debt. Hence, the first month you pay 1.5% of $1,000 in interest. That is $15 in interest. So, the remaining $35 is deducted from your debt, which leaves you with a debt of $965.00. The next month you pay interest of 1.5% of $965.00, which is $14.48. Hence, you can
