
single statement that initializes x to 0 at the time it is defined.

```cpp
int x = 0;
```

- 17. Is the following code legal? Why or why not?

```cpp
const int LIMIT = 100;
int array[LIMIT] = {0};
```

- 18. Write a cout statement so the variable division is displayed in a field of eight spaces, in fixed-point notation, with a decimal point and two decimal digits.

- 19. Write a cout statement so the variable profit is displayed in a field of 12 spaces, in fixed-point notation, with a decimal point and four decimal digits.

- 20. What header file must be included
  - A) to perform mathematical functions like sqrt?
  - B) to use files?
  - C) to use stream manipulators like setprecision?

## Algorithm Workbench

- 21. A bowling alley is offering a prize to the bowler whose average score from bowling three games is the lowest. Write a pseudocode algorithm for a program that inputs three bowling scores and calculates and displays their average.

- 22. Pet World offers a 15% discount to senior citizens. Write a pseudocode algorithm for a program that inputs the amount of a sales, then calculates and displays both the amount the customer saves and the amount they must pay.

- 23. A retail store grants its customers a maximum amount of credit. Each customer's available credit is his or her maximum amount of credit minus the amount of credit used. Write a pseudocode algorithm for a program that asks for a customer's maximum credit and amount of credit used, then calculates and displays the customer's available credit.

- 24. Little Italy Pizza charges $12.00 for a 12-inch diameter sausage pizza and $14.00 for a 14-inch diameter sausage pizza. Write the pseudocode algorithm that calculates and displays how much each of these earns the establishment per square inch of pizza sold. (Hint: you will need to first calculate how many square inches there are in each pizza.)

## Predict the Output

- 25. Trace the following programs and tell what each will display. (Some require a calculator.)

  A) (Assume the user enters 38711. Use a calculator.)

```cpp
#include <iostream>
using namespace std;

int main()
{
    double salary, monthly;
    cout << "What is your annual salary? ";
    cin >> salary;
    monthly = static_cast<double>(salary) / 12;
    cout << "Your monthly wage is " << monthly << endl;
    return 0;
}
```

  B)

```cpp
#include <iostream>
using namespace std;
int main() {
    long x, y, z;
    x = 2; y = 4;
    z = x + y;
    cout << z;
    return 0;
    cout << x << " + " << y << " = " << z << endl;
}
```

  C)

```cpp
#include <iostream>
using namespace std;
#define MAX "100000"
#define MIN "1"
#define MSG "The sum is: "
int main() {
    cout << MAX << " " << MIN;
    cout << "In " << MSG << " " << MAX << " + " << MIN << " = " << MAX + MIN << endl;
    return 0;
}
```

- 26. A) (Assume the user enters George Washington.)

```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string firstName;
    cout << "What is your name? ";
    cin >> firstName;
    cout << "Hello, " << firstName << endl;
    return 0;
}
```

  B) (Assume the user enters George Washington.)

```cpp
#include <iostream>
#include <string>
using namespace std;
int main() {
    string overloaded;
    cout << "What is your name? ";
    getline(cin, overloaded);
    cout << "Hello " << overloaded << endl;
    return 0;
}
```

  C) (Assume the user enters 36720152. Use a calculator.)

```cpp
#include <iostream>
using namespace std;
int main()
{
    long seconds;
    double minutes, hours, days, weeks, years;
    cout << "Enter the number of seconds that you've elapsed since one time in the past until now: ";
    cin >> seconds;
    cout << "It's " << seconds << " seconds.";
    minutes = seconds / 60;
    hours = minutes / 60;
    days = hours / 24;
    weeks = days / 7;
    years = days / 365;
    cout << "That's " << minutes << " minutes, " << hours << " hours, " << days << " days, " << weeks << " weeks, " << years << " years.";
    return 0;
}
```

## Find the Errors

- 27. Each of the following programs has some errors. Locate as many as you can.

  A)

```cpp
using namespace std;
int main()
{
    double number1, number2, sum;

    cout << "Enter a number: ";
    cin >> number1;
    cout << "Enter another number: ";
    cin >> number2;

    sum = number1 + number2;

    cout << "The sum of the two numbers is " << sum
    << endl;

    return 0;
}
```

  B)

```cpp
#include <iostream>
using namespace std;

int main()
{
    int number1, number2;

    double quotient;

    cout << "Enter two numbers and I will
    divide them." << endl;
    cout << "The first by the second for you." << endl;
    cin >> number1; number2;
    cout << "number1: ";
    cin >> number1;
    cout << "number2: ";
    cin >> number2;
    quotient = static_cast<double>(number1)/number2;
    cout << quotient;
}
```

- 28. A)

```cpp
using namespace std;

int main()
{
    int number1, number2, product;

    cout << "Enter two numbers and I will
    multiply them." << endl;
    cout << "The first by the second for you." << endl;
    cin >> number1 >> number2;
    number1 = 50;
    number2 = 50;
    product = number1 * number2;
    cout << "The product of number1 * number2 is " << product << endl;
    return 0;
}
```

- 28. B)

```cpp
#include <iostream>
using namespace std;

int main()
{
    int number1, number2;

    cout << "Enter two numbers and I will
    multiply them." << endl;
    cout << "The first by the second for you." << endl;
    cin >> number1 >> number2;
    number1 = 50;
    number2 = 50;
    product = number1 * number2;
    cout << "The product of number1 * number2 is " << product << endl;
    return 0;
}
```

- 29. A)

```
Pseudocode:
using namespace std;
main
{
    double number; int half;
    cout << "Enter a number and I will divide
    cin >> number;
    half = int(number / 2);
    cout << "half is ";
    cout << half << endl;
}
```

- 29. B)

```
Pseudocode:
Input (name);
Output ("Hello ");
Output (name);
repeat
    Output ("Enter your name ");
    Input (name);
until name = "END"
Output ("Press the ENTER key to end this program ");
    Input (END)
return 0;
}
```

## Soft Skills

Often programmers work in teams with other programmers to develop a piece of software. It is important that the team members be able to communicate clearly with one another.

- 30. Suppose you and a fellow student have been assigned to develop together the pizza cost program described in Problem 24. You have developed a pseudocode algorithm for the program and handed it to your partner. Your partner has developed a flowchart for the program. Write a paragraph that you might email back clearly explaining how the algorithm works, what steps must be done, why they must be done in a particular order, and why the calculations you have specified in the pseudocode algorithm are correct. Write your answer using full English sentences with correct spelling and grammar.

## Programming Challenges

### 1. Miles per Gallon

Write a program that calculates a car’s gas mileage. The program should ask the user to enter the number of gallons of gas the car can hold and the number of miles it can be driven on a full tank. It should then calculate and display the number of miles per gallon the car gets.

### 2. Stadium Seating

There are three seating categories at a stadium. For a softball game, Class A seats cost $15, Class B seats cost $12, and Class C seats cost $9. Write a program that asks how many tickets for each class of seats were sold, and then displays the amount of income generated from ticket sales. Format your dollar amount in a fixed-point notation with two decimal points, and make sure the decimal point is always displayed.

![](img/c9f24889fd2f47832bbfd58a740f2229_287_0.png)

Solving the Stadium Seating Problem

### 3. Housing Costs

Write a program that asks the user to enter their monthly costs for each of the following housing-related expenses:

- rent or mortgage payment
- utilities
- phone
- cable

The program should then display the total monthly cost of these expenses, and the total annual cost of these expenses.
