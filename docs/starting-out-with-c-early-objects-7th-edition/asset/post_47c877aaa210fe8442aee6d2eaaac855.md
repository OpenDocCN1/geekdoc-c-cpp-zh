
termination code that commonly represents an unsuccessful exit under the current operating system. Here is an example of its use:

```
exit(EXIT_FAILURE);
```

The constant EXIT_SUCCESS is defined as the termination code that commonly represents a successful exit under the current operating system. Here is an example:

```
exit(EXIT_SUCCESS);
```

Because 0 is considered good programming practice to terminate a program at the end of the main function, many programmers use exit() only to handle error conditions.

> WARNING! exit() is a nonstructured programming technique. Use with caution.

## Checkpoint

### 6.24 Is it required that overloaded functions have different return types, different parameter lists, or both?

### 6.25 What is the output of the following program?

```
#include <iostream>
using namespace std;

void showWhile(double, double);

int main()
{
   double x = 1.2, y = 4.5;

   showWhile(x, y);
   return 0;
}
```

```
void swap(double *p1, double *p2)
{
    double temp;
    temp = *p1; *p1 = *p2;
    *p2 = temp;
}
```

### 6.26 What is the output of the following program?

```
def minmax(*args):
    minimum = args[0]
    maximum = args[0]
    for i in args[1:]:
        if i < minimum:
            minimum = i
        if i > maximum:
            maximum = i
    return (minimum, maximum)
```

```
x = 2, y = 4, z = 6
x = minmax(x, y, z)
print(x)
```

```
def minmax(val1, val2):
    if val1 < val2:
        return (val1, val2)
    else:
        return (val2, val1)
minmax_val = static_method(val1)
```

## 6.16 Stubs and Drivers

Stubs and drivers are very helpful tools for testing and debugging programs that use functions. They allow you to test the individual functions in a program, in isolation from the parts of the program that call the functions.

A stub is a dummy function that is called instead of the actual function it represents. It usually displays a test message acknowledging that it was called, and nothing more. For example, if a stub were used for the showHealth function in Program 6-14 (the modular health club membership program), it might look like this:

```
// stub for the showHealth function
void showHealth(string memberType, double rate, int months)
{
   cout << "The function showHealth was called with arguments:\n"
        << "Member type: " << memberType << endl
        << "Rate: " << rate << endl
        << "Months: " << months << endl << endl;
}
```

Here is example output of the program if it were run with this stub instead of with the actual showHealth function. Input is shown in bold.

```
Health Club Membership Menu
1. Standard Adult Membership
2. Child Membership
3. Senior Citizen Membership
4. Quit the Program
Enter your choice: 1 [Enter]
How many months? [type]
Member type: Adult
Rate: 40
Months: 12
Standard Adult Membership
Health Club Membership Menu
1. Standard Adult Membership
2. Child Membership
3. Senior Citizen Membership
4. Quit the Program
Enter your choice: 4 [Enter]
```

As you can see, by replacing an actual function with a stub, you can concentrate your testing efforts on the parts of the program that call the function. Primarily, the stub allows you to test whether your program is calling a function with the right arguments and to confirm that valid values are being passed to the function. If the stub represents a function that returns a value, then the stub should return a test value. This helps you confirm that the return value is being handled properly. When the parts of the program that call a function are stubbed out to your satisfaction, you can move on to testing and debugging the actual functions themselves. This is where drivers become useful.

A driver is a program that feeds a function by simply calling it. If the function accepts any arguments, the driver passes test data. If the function returns a value, the driver displays the return value on the screen. This allows you to see how the function performs in isolation from the rest of the program will eventually be part of.

Program 6-39 is a driver for testing the showFees function in the health club membership program.

### Program 6-39

```
// This program has a driver for testing the showFees function.

#include <iostream>
using namespace std;

void showFees(double, int);

int main()
{
   const double ADULT = 40.00,
                CHILD = 20.00,
                SENIOR = 30.00;

   cout << "Calling the showFees function with arguments "
        << "<Adult>, 40.00, 5";
   showFees(ADULT, 5);

   cout << "Calling the showFees function with arguments "
        << "<Child>, 20.00, 2";
   showFees(CHILD, 20.00, 2);

   cout << "Calling the showFees function with arguments "
        << "<Senior>, 30.00, 4";
   showFees(SENIOR, 30.00, 4);

   return 0;
}

// Definition of function showFees.
// This function displays the membership
// fees for a given number of months.
void showFees(double memberRate, int months)
{
   cout << "The total fees are $"
        << (memberRate * months) << endl;
}
```

```
* This function uses the membership type, months *
* rate and number of months passed to it as arguments *
* to compute and print a member's total charges. *
* *******************************************************/
void showMembership(string memberType, double rate, int months)
{
    cout << endl;
    cout << "Membership Type : ";
    switch(memberType)
    {
        case ADULT: cout << "Adult";
        case CHILD: cout << "Child";
        case SENIOR: cout << "Senior";
    }
    cout << "\nMonthly rate $";
    cout << rate;
    cout << "\nNumber of months : ";
    cout << months;
    cout << "\nTotal charges : $" << rate * months << endl;
}
```

Program Output

```
Calling the showFees Function with arguments Adult, 40.00, 1.
Membership Type : Adult Monthly rate $40
Number of months : 1
Total charges : $1200
Calling the showFees Function with arguments Child, 20.00, 2.
Membership Type : Child Monthly rate $20
Number of months : 2
Total charges : $400
Calling the showFees Function with arguments Senior, 30.00, 4.
Membership Type : Senior Monthly rate $30
Number of months : 4
Total charges : $1200
```

As shown in Program 6-39, a driver can be used to thoroughly test a function. It can repeatedly call the function with different test values as arguments. When the function performs as expected, the function calls can be placed into the actual program it will be part of.

## 6.17 Little Lotto Case Study

### Problem Statement

The mathematics department of Jefferson Junior High School wants a program developed that will illustrate basic probability for their students in an entertaining way. In particular they want a program called “Little Lotto” that simulates a lottery. In this program students can specify the number of numbers in the selection set (1-12) and the number of numbers patrons must pick and match to the winning numbers (between 1 and the size of the selection set). The order of the selected numbers is not significant. It will report the patron’s chances of winning as both a number and a probability.

### Example Output

This example output clarifies exactly what the department wants the program to do.

```
This program will tell you your probability of winning
“Little Lotto”.
How many numbers (1-12) are there to pick from? 12
How many numbers must you pick to play? 3
Your chance of winning the lottery is 1 chance in
220
THAT is a probability of 0.0012
```

### Program Design

### Program Steps

- 1. Get and validate how many numbers there are to choose from (n).
- 2. Get and validate how many of these numbers must be selected (k).
- 3. Compute the number of ways a set of x items can be selected from a set of n items.
- 4. Report to the player his chance of winning and his probability of winning.

### Program Modules

The program will be designed as a set of modules, each having a specific function. Here are the modules that will be used:

| Function | Description |
| :--- | :--- |
| main | This function explains the "game", organizes calls to other functions, and reports results. |
| getLotteryInfo | This function gets and validates the number of numbers to select from (n) and the number that must be chosen (k). |
| computeWays | This function computes the number of different sets of size k that can be chosen from n numbers. |
| factorial | This function computes factorial. It is used by computeWays. |

### Program Organization

In previous chapters hierarchy charts were used to illustrate the relationship of actions that a program must carry out. However, they are more often used to illustrate the relationships of program modules. In this chapter they are organized into a set of functions. The following hierarchy chart illustrates the organization of the Little Lotto program. Notice that it clarifies which functions call which other functions.

### Figure 6-15

![](img/c9f24889fd2f47832bbfd58a740f2229_616_0.png)

```
int pickFrom;
int selectFrom;    // Number of values available
                   // Number of values that must be chosen
```

### Variables and values whose values will be output
