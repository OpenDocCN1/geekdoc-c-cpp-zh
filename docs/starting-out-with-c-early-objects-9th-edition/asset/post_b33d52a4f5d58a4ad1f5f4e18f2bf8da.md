
### Program 4-10 (continued)

```cpp
int choice;       // Menu choice
int months;       // Number of months
double charges;   // Monthly charges

// Display the menu and get the user's choice
cout << "\tHealth Club Membership Menu\n\n";
cout << "1. Standard Adult Membership\n";
cout << "2. Child Membership\n";
cout << "3. Senior Citizen Membership\n";
cout << "4. Quit the Program\n\n";
cout << "Enter your choice: ";
cin >> choice;

// Set the numeric output formatting
cout << fixed << showpoint << setprecision(2);

// Use the menu selection to execute the correct set of actions
if (choice == 1)
{
    cout << "For how many months? ";
    cin >> months;
    charges = months * ADULT_RATE;
    cout << "\nThe total charges are $" << charges << endl;
}
else if (choice == 2)
{
    cout << "For how many months? ";
    cin >> months;
    charges = months * CHILD_RATE;
    cout << "\nThe total charges are $" << charges << endl;
}
else if (choice == 3)
{
    cout << "For how many months? ";
    cin >> months;
    charges = months * SENIOR_RATE;
    cout << "\nThe total charges are $" << charges << endl;
}
else if (choice != 4)
{
    cout << "\nThe valid choices are 1 through 4.\n"
        << "Run the program again and select one of those.\n";
}
return 0;
}
```

### Program Output with Example Input Shown in Bold

Health Club Membership Menu
1. Standard Adult Membership
2. Child Membership
3. Senior Citizen Membership
4. Quit the Program
Enter your choice: 3[Enter]
For how many months? 4[Enter]
The total charges are $400.00

Notice that three double constants ADULT_RATE, CHILD_RATE, and SENIOR_RATE are defined in lines 10 through 12. These constants hold the monthly membership rates for adult, child, and senior citizen memberships. Also notice that the program lets the user know when an invalid menu choice is made. If a number other than 1, 2, 3, or 4 is entered, an error message is printed. This is known as input validation.

## Nested if Statements

**CONCEPT:** To test more than one condition, an if statement can be nested inside another if statement.

It is possible for one if statement or if/else statement to be placed inside another one. This construct, called a nested if, allows you to test more than one condition to determine which block of code should be executed. For example, consider a banking program that determines whether a bank customer qualifies for a special low interest rate on a loan. To qualify, two conditions must exist:

- 1. The customer must be currently employed.
- 2. The customer must have recently graduated from college (in the past two years).

### Figure 4-7

![](img/b0fd593dc94af7459b788a558d2ae110_219_0.png)

If we follow the flow of execution in this diagram, we see that first the expression employed == 'Y' is tested. If this expression is false, there is no need to perform any other tests. We know that the customer does not qualify for the special interest rate. If the expression is true, however, we need to test the second condition. This is done with a nested decision structure that tests the expression recentGrad == 'Y'. If this expression is also true, then the customer qualifies for the special interest rate. If this second expression is false, the customer does not qualify. Program 4-11 shows the code that corresponds to the logic of the flowchart. It nests one if/else statement inside another one.

### Program 4-11

```cpp
// This program determines whether a loan applicant qualifies for
// a special loan interest rate. It uses nested if/else statements.
#include <iostream>
using namespace std;

int main()
{
   char employed, // Currently employed? (Y or N)
      recentGrad; // Recent college graduate? (Y or N)

   // Is the applicant employed and a recent college graduate?
   cout << "Answer the following questions\n";
   cout << "with either Y for Yes or N for No.\n";

   cout << "Are you employed? ";
   cin >> employed;
   cout << "Have you graduated from college in the past two years? ";
   cin >> recentGrad;

   // Determine the applicant's loan qualifications
   if (employed == 'Y')
   {
      if (recentGrad == 'Y') // Employed and a recent grad
      {
         cout << "You qualify for the special interest rate.\n";
      }
      else // Employed but not a recent grad
      {
         cout << "You must have graduated from college in the past\n";
         cout << "two years to qualify for the special interest rate.\n";
      }
   }
```

### Program 4-11 (continued)

```cpp
33 else // Not employed
34 {
35 cout << "You must be employed to qualify for the "
36 << "special interest rate. \n";
37 }
38 return 0;
39 }
```

### Program Output with Example Input Shown in Bold

Answer the following questions
with either Y for Yes or N for No.
Are you employed? N[Enter]
Have you graduated from college in the past two years? Y[Enter]
You must be employed to qualify for the special interest rate.

### Program Output with Other Example Input Shown in Bold

Answer the following questions
with either Y for Yes or N for No.
Are you employed? Y[Enter]
Have you graduated from college in the past two years? N[Enter]
You must have graduated from college in the past
two years to qualify for the special interest rate.

### Program Output with Other Example Input Shown in Bold

Answer the following questions
with either Y for Yes or N for No.
Are you employed? Y[Enter]
Have you graduated from college in the past two years? Y[Enter]
You qualify for the special interest rate.

Let's take a closer look at this program. The if statement that begins on line 21 tests the expression employed == 'Y'. If the expression is true, the inner if statement that begins on line 23 is executed. However, if the outer expression is false, the program jumps to line 33 and executes the statements in the outer else block instead.

When you are debugging a program with nested if/else statements, it's important to know which if statement each else goes with. The rule for matching each else with the proper if is this: An else goes with the closest previous if statement that doesn't already have its own else. This is easier to see when the statements are properly indented. Figure 4-8 shows lines similar to lines 21 through 37 of Program 4-11. It illustrates how each else should line up with the if it belongs to. These visual cues are important because nested if statements can be very long and complex.

### Figure 4-8

![](img/b0fd593dc94af7459b788a558d2ae110_222_0.png)

## Checkpoint

4.21 If you execute the following code, what will it display if the user enters 5? 15? 30? -1?

```cpp
cout << "Enter a number: ";
cin >> number;
if (number > 0)
{
    cout << "Zero ";
    if (number > 10)
    {
        cout << "Ten ";
        if (number > 20)
        {
            cout << "Twenty ";
        }
    }
}
```

4.22 If you execute the following code, what will it display if the user enters 15 18? 15 10? 9 7?

```cpp
cout << " Enter the number of team wins and number of team losses: ";
cin >> teamWins >> teamLosses;
if (teamWins > teamLosses)
{
    if(teamWins > 10)
        cout << "You are the champions. \n";
    else
        cout << "You have won more than 50% of your games. \n";
}
else
    cout << "Good luck in the rest of your games. ";
```

## 4.7 Logical Operators

**CONCEPT:** Logical operators connect two or more relational expressions into one or reverse the logic of an expression.

In the previous section you saw how a program tests two conditions with two if statements. In this section you will see how to use logical operators to combine two or more relational expressions into one. Table 4-6 lists C++'s logical operators.

| Operator | Meaning | Effect |
|---|---|---|
| && | AND | Connects two expressions into one. Both expressions must be true for the overall expression to be true. |
| \|\| | OR | Connects two expressions into one. One or both expressions must be true for the overall expression to be true. It is only necessary for one to be true, and it does not matter which. |
| ! | NOT | Reverses the “truth” of an expression. It makes a true expression false and a false expression true. |

### The && Operator

The && operator is known as the logical AND operator. It takes two expressions as operands and creates an expression that is true only when both subexpressions are true. Here is an example of an if statement that uses the && operator:

```cpp
if ((temperature < 20) && (minutes > 12))
    cout << "The temperature is in the danger zone.";
```

Notice that both of the expressions being ANDed together are complete expressions that evaluate to true or false. First temperature < 20 is evaluated to produce a true or false result. Then minutes > 12 is evaluated to produce a true or false result. Then, finally, these two results are ANDed together to arrive at a final result for the entire expression. The cout statement will only be executed if temperature is less than 20 AND minutes is greater than 12. If either relational test is false, the entire expression is false and the cout statement is not executed.

Table 4-7 shows a truth table for the && operator. The truth table lists all the possible combinations of values that two expressions may have and the resulting value returned by the && operator connecting the two expressions. As the table shows, both subexpressions must be true for the && operator to return a true value.
