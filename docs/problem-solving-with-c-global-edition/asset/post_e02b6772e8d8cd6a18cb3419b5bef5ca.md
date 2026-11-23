
## EXAMPLE

```
if ((temperature < -10) && (day == SUNDAY))
    cout << "Stay home.";
else if (temperature < -10) && (day != SUNDAY)
    cout << "Stay home, but call work.";
else if (temperature >= 0) //and temperature >= -10
    cout << "Dress warm.";
else //temperature > 0
    cout << "Work hard and play hard.";
```

The Boolean expressions are checked in order until the first true Boolean expression is encountered, and then the corresponding statement is executed. If none of the Boolean expressions is true, then the Statement_For_All_Other_Possibilities is executed.

## PROGRAMMING EXAMPLE State Income Tax

Display 3.5 contains a program that uses a multiway if-else statement. The program takes the taxpayer's net income rounded to a whole number of dollars and computes the state income tax due on this net income. This state computes tax according to the following rate schedule:

- 1. No tax is paid on the first $15,000 of net income.
- 2. A tax of 5 percent is assessed on each dollar of net income from $15,001 to $25,000.
- 3. A tax of 10 percent is assessed on each dollar of net income over $25,000.

The program defined in Display 3.5 uses a multiway if-else statement with one action for each of these three cases. The condition for the second case is actually more complicated than it needs to be. The computer will not get to the second condition unless it has already tried the first condition and found it to be false. Thus, you know that whenever the computer tries the second condition, it will know that net_income is greater than 15000. Hence, you can replace the line

```
else if ((net_income > 15000) && (net_income <= 25000))
```

with the following, and the program will perform exactly the same:

```
else if (net_income <= 25000)
```

## DISPLAY 3.5 Multiway if-else Statement

```
//Program to compute state income tax.
#include <iostream>
using namespace std;
//This program outputs the amount of state income tax due computed
//as follows: no tax on income up to $15,000; 5% on income between
//$15,001 and $25,000; 10% on income over $25,000.
int main()
{
   int net_income;
   double tax_bill;
   double five_percent_tax, ten_percent_tax;

   cout << "Enter net income (rounded to whole dollars) $";
   cin >> net_income;

   if (net_income <= 15000)
      tax_bill = 0;
   else if ((net_income > 15000) && (net_income <= 25000))
      //5% of amount over $15,000
      tax_bill = (0.05 * (net_income - 15000));
   else //net_income > $25,000
   {
      //five_percent_tax = 5% of income from $15,000 to $25,000.
      five_percent_tax = 0.05 * 10000;
      //ten_percent_tax = 10% of income over $25,000.
      ten_percent_tax = 0.10 * (net_income - 25000);
      tax_bill = (five_percent_tax + ten_percent_tax);
   }

   cout.setf(ios::fixed);
   cout.setf(ios::showpoint);
   cout.precision(2);
   cout << "Net income = $" << net_income << endl
        << "Tax bill = $" << tax_bill << endl;

   return 0;
}
```

## Sample Dialogue

```
Enter net income (rounded to whole dollars) $25100
Net income = $25100.00
Tax bill = $510.00
```

## SELF-TEST EXERCISES

- 5. What output will be produced by the following code, when embedded in a complete program?

```
int x = 2;
cout << "Start\n";
if (x <= 3)
    if (x == 0)
        cout << "Hello from the second if.\n";
    else
        cout << "Hello from the else.\n";
cout << "End\n";
cout << "Start again\n";
if (x > 3)
    if (x == 0)
        cout << "Hello from the second if.\n";
    else
        cout << "Hello from the else.\n";
cout << "End again\n";
```

- 6. What output will be produced by the following code, when embedded in a complete program?

```
int extra = 2;
if (extra < 0)
    cout << "small";
else if (extra == 0)
    cout << "medium";
else
    cout << "large";
```

- 7. What would be the output in Self-Test Exercise 6 if the assignment were changed to the following?

```
int extra = -37;
```

- 8. What would be the output in Self-Test Exercise 6 if the assignment were changed to the following?

```
int extra = 0;
```

- 9. What output will be produced by the following code, when embedded in a complete program?

```
int x = 200;
cout << "Start\n";
if (x < 100)
    cout << "First Output.\n";
else if (x > 10)
    cout << "Second Output.\n";
else
    cout << "Third Output.\n";
    cout << "End.\n";
```

- 10. What would be the output in Self-Test Exercise 9 if the Boolean expression (x > 10) were changed to (x > 100)?

- 11. What output will be produced by the following code, when embedded in a complete program?

```
int x = SOME_CONSTANT;
cout << "Start\n";
if (x < 100)
    cout << "First Output.\n";
else if (x > 100)
    cout << "Second Output.\n";
else
cout << "x <= 100" << endl;
cout << "End.\n";
```

SOME_CONSTANT is a constant of type int. Assume that neither "First Output." nor "Second Output." is output. So, you know the value of x is 100.

- 12. Write a multiway if-else statement that classifies the value of an int variable n into one of the following categories and writes out an appropriate message:

n < 0 or 0 <= n <= 100 or n > 100

- 13. Given the following declaration and output statement, assume that this has been embedded in a correct program and is run. What is the output?

```
enum Direction { N, S, E, W };
//...
cout << W << " " << E << " " << S << " " << N << endl;
```

- 14. Given the following declaration and output statement, assume that this has been embedded in a correct program and is run. What is the output?

```
enum Direction { N = 5, S = 7, E = 1, W };
// ...
cout << W << " " << E << " " << S << " " << N << endl;
```

## The switch Statement

You have seen if-else statements used to construct multiway branches. The switch statement is another kind of C++ statement that also implements multiway branches. A sample switch statement is shown in Display 3.6. This particular switch statement has four regular branches and a fifth branch for illegal input. The variable grade determines which branch is executed. There is one branch for each of the grades 'A', 'B', and 'C'. The grades 'D' and 'F' cause the same branch to be taken, rather than having a separate action for each of 'D' and 'F'. If the value of grade is any character other than 'A', 'B', 'C', 'D', or 'F', then the cout statement after the identifier default is executed.

## DISPLAY 3.6 A switch Statement (part 1 of 2)

```
1 //Program to illustrate the switch statement.
2 #include <iostream>
3 #include <cstdlib>
4 using namespace std;
5 int main()
6 {
7 char grade;
8 cout << "Enter your midterm grade and press Return: ";
9 cin >> grade;
10 switch (grade)
11 {
12 case 'A':
13 cout << "Excellent. "
14 << "You need not take the final.\n";
15 break;
16 case 'B':
17 cout << "Very good. ";
18 grade = 'A';
19 cout << "Your midterm grade is now "
20 << grade << endl;
21 break;
22 case 'C':
23 cout << "Passing.\n";
24 break;
25 case 'D':
26 case 'F':
27 cout << "Not good. "
28 << "Go study.\n";
29 break;
30 default:
31 cout << "That is not a possible grade.\n";
32 }
33 cout << "End of program.\n";
34 return 0;
}
```

## Sample Dialogue 1

```
Enter your midterm grade and press Return: A
Excellent. You need not take the final.
End of program.
```

## Sample Dialogue 2

```
Enter your midterm grade and press Return: B
Very good. Your midterm grade is now A.
End of program.
```

## Sample Dialogue 3

```
Enter your midterm grade and press Return: D
Not good. Go study.
End of program.
```

## Sample Dialogue 4

```
Enter your midterm grade and press Return: E
That is not a possible grade.
End of program.
```

The syntax and preferred indenting pattern for the switch statement are shown in the sample switch statement in Display 3.6 and in the box entitled “switch Statement.”
When a switch statement is executed, one of a number of different branches is executed. The choice of which branch to execute is determined by a controlling expression given in parentheses after the keyword switch. The controlling expression in the sample switch statement shown in Display 3.6 is of type char. The controlling expression for a switch statement must always return either a bool value, an enum constant, one of the integer types, or a character. When the switch statement is executed, this controlling expression is evaluated and the computer looks at the constant values given after the various occurrences of the case identifier. If it finds a constant that equals the value of the controlling expression, it executes the code for that case. For example, if the expression evaluates to 'B', then it looks for the following and executes the statements that follow this line:

```
case 'B':
```
