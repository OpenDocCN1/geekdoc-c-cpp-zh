

```cpp
if (numBooks < 1)
    numCoupons = 0;
else if (numBooks < 3)
    numCoupons = 1;
else if (numBooks < 5)
    numCoupons = 2;
else
    numCoupons = 3;
cout << "The number of coupons to give is " << numCoupons << endl;
return 0;
}
```

| If the customer purchases this many books... | ...This many coupons are given. |
|---|---|
| 1 | |
| 2 | |
| 3 | |
| 4 | |
| 5 | |
| 10 | |

4.19 Write an if/else if statement that carries out the following logic. If the value of variable quantityOnHand is equal to 0, display the message “Out of stock”. If the value is greater than 0, but less than 10, display the message “Reorder”. If the value is 10 or more do not display anything.

4.20 Write an if/else if statement that performs the same actions as in the above question when the value of quantityOnHand is equal to 0 or is greater than 0, but less than 10. However, when the value is 10 or more it should display the message “Quantity OK”.

## 4.5 Menu-Driven Programs

CONCEPT: A menu is a set of choices presented to the user. A menu-driven program allows the user to determine the course of action by selecting it from the menu.

A menu is a screen displaying a set of choices the user selects from. For example, a program that keeps a mailing list might give you the following menu:

- 1. Add a name to the list.
- 2. Remove a name from the list.
- 3. Change a name in the list.
- 4. Print the list.
- 5. Quit the program.

The user selects one of the operations by entering its number. Entering 4, for example, causes the mailing list to be printed, and entering 5 causes the program to end. The if/else if structure can be used to set up such a menu. After the user enters a number, it compares the number to the available selections and executes the statements that perform the requested operation.

Program 4-10 calculates the charges for membership in a health club. The club has three membership packages to choose from: standard adult membership, child membership, and senior citizen membership. The program presents a menu that allows the user to choose the desired package and then calculates the cost of the membership.

### Program 4-10

```cpp
// This menu-driven program uses an if/else statement to carry
// out the correct set of actions based on the user's menu choice.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
// Constants for membership rates
const double ADULT_RATE = 120.0;
const double CHILD_RATE = 60.0;
const double SENIOR_RATE = 100.0;

int choice; // Menu choice
int months; // Number of months
double charges; // Monthly charges

// Display the menu and get the user's choice
cout << " Health Club Membership Menu\n\n";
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
{ cout << "For how many months? ";
cin >> months;
charges = months * ADULT_RATE;
cout << "\nThe total charges are $" << charges << endl;
}
else if (choice == 2)
{ cout << "For how many months? ";
cin >> months;
charges = months * CHILD_RATE;
cout << "\nThe total charges are $" << charges << endl;
}
else if (choice == 3)
{ cout << "For how many months? ";
cin >> months;
charges = months * SENIOR_RATE;
cout << "\nThe total charges are $" << charges << endl;
}
else if (choice != 4)
{ cout << "\nThe valid choices are 1 through 4.\n"
   << "Run the program again and select one of those.\n";
}
return 0;
}
```

Health Club Membership Menu
1. Standard Adult Membership
2. Child Membership
3. Senior Citizen Membership
4. Quit the Program
Enter your choice: 3[Enter]
For how many months? 4[Enter]
The total charges are $400.00

Notice that three double constants ADULT_RATE, CHILD_RATE, and SENIOR_RATE are defined in lines 10 through 12. These constants hold the monthly membership rates for adult, child, and senior citizen memberships. Also notice that the program lets the user know when an invalid menu choice is made. If a number other than 1, 2, 3, or 4 is entered, an error message is printed. This is known as *input validation*.

## 4.6 Nested if Statements

CONCEPT: To test more than one condition, an if statement can be nested inside another if statement.

It is possible for one if statement or if/else statement to be placed inside another one. This construct, called a *nested if*, allows you to test more than one condition to determine which block of code should be executed. For example, consider a banking program that determines whether a bank customer qualifies for a special low interest rate on a loan. To qualify, two conditions must exist:

- 1. The customer must be currently employed.
- 2. The customer must have recently graduated from college (in the past two years).

Figure 4-7 shows a flowchart for an algorithm that could be used in such a program.

### Figure 4-7

![](img/34e6087a6b084e502c9233c5b61bc3ee_210_0.png)

If we follow the flow of execution in this diagram, we see that first the expression employed == 'Y' is tested. If this expression is false, there is no need to perform any other tests. We know that the customer does not qualify for the special interest rate. If the expression is true, however, we need to test the second condition. This is done with a nested decision structure that tests the expression recentGrad == 'Y'. If this expression is also true, then the customer qualifies for the special interest rate. If this second expression is false, the customer does not qualify. Program 4-11 shows the code that corresponds to the logic of the flowchart. It nests one if/else statement inside another one.

### Program 4-11

```cpp
// This program determines whether a loan applicant qualifies for
// a special loan interest rate. It uses nested if/else statements.
#include <iostream>
using namespace std;

int main()
{
    char employed,     // Currently employed? (Y or N)
         recentGrad;   // Recent college graduate? (Y or N)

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
    else // Not employed
    {
    cout << "You must be employed to qualify for the "
    << "special interest rate. \n";
    }
    return 0;
}
```

Program Output with Example Input Shown in Bold

Answer the following questions
with either Y for Yes or N for No.
Are you employed? N[Enter]
Have you graduated from college in the past two years? Y[Enter]
You must be employed to qualify for the special interest rate.

Program Output with Other Example Input Shown in Bold

Answer the following questions
with either Y for Yes or N for No.
Are you employed? Y[Enter]
Have you graduated from college in the past two years? N[Enter]
You must have graduated from college in the past
two years to qualify for the special interest rate.

Program Output with Other Example Input Shown in Bold

Answer the following questions
with either Y for Yes or N for No.
Are you employed? Y[Enter]
Have you graduated from college in the past two years? Y[Enter]
You qualify for the special interest rate.

Let's take a closer look at this program. The if statement that begins on line 21 tests the expression employed == 'Y'. If the expression is true, the inner if statement that begins on line 23 is executed. However, if the outer expression is false, the program jumps to line 33 and executes the statements in the outer else block instead.

