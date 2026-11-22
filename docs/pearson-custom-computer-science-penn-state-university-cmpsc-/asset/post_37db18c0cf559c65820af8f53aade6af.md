
## Program 1

### (continued)

### Program Output with Example Input Shown In Bold

```
Enter the employee's number: 489 [Enter]
Enter the employee's name: Jill Smith [Enter]
How many hours did the employee work? 40 [Enter]
What is the employee's hourly pay rate? 20 [Enter]
Here is the employee's payroll data:
Name: Jill Smith
Number: 489
Hours worked: 40
Hourly pay rate: 20
Gross pay: $800.00
```

> **NOTE:** Program 1 has the following call, in line 26, to cin's ignore member function:
> cin.ignore();
> Recall that the ignore function causes cin to ignore the next character in the input buffer. This is necessary for the getline function to work properly in the program.

> **NOTE:** The contents of a structure variable cannot be displayed by passing the entire variable to cout. For example, assuming employee is a PayRoll structure variable, the following statement will not work:
> cout << employee << endl; // Will not work!
> Instead, each member must be separately passed to cout.

As you can see from Program 1, structure members that are of a primitive data type can be used with cin, cout, mathematical statements, and any operation that can be performed with regular variables. The only difference is that the structure variable name and the dot operator must precede the name of a member. Program 2 shows the member of a structure variable being passed to the pow function.

## Program 2

```cpp
// This program stores data about a circle in a structure.
#include <iostream>
#include <cmath> // For the pow function
#include <iomanip>
using namespace std;

// Constant for pi.
const double PI = 3.14159;

// Structure declaration
struct Circle
{
    double radius;    // A circle's radius
    double diameter;  // A circle's diameter
    double area;      // A circle's area
};

int main()
{
    Circle c;   // Define a structure variable

    // Get the circle's diameter.
    cout << "Enter the diameter of a circle: ";
    cin >> c.diameter;

    // Calculate the circle's radius.
    c.radius = c.diameter / 2;

    // Calculate the circle's area.
    c.area = PI * pow(c.radius, 2.0);

    // Display the circle data.
    cout << fixed << showpoint << setprecision(2);
    cout << "The radius and area of the circle are:\n";
    cout << "Radius: " << c.radius << endl;
    cout << "Area: " << c.area << endl;
    return 0;
}
```

> Program Output with Example Input Shown In Bold
> Enter the diameter of a circle: 10 [Enter]
> The radius and area of the circle are:
> Radius: 5
> Area: 78.54

## Comparing Structure Variables

You cannot perform comparison operations directly on structure variables. For example, assume that circle1 and circle2 are Circle structure variables. The following statement will cause an error.

```
if (circle1 == circle2) // Error!
```

In order to compare two structures, you must compare the individual members, as shown in the following code.

```
if (circle1.radius == circle2.radius &&
    circle1.diameter == circle2.diameter &&
    circle1.area == circle2.area)
```

## Initializing a Structure

**CONCEPT:** The members of a structure variable may be initialized with starting values when the structure variable is defined.

A structure variable may be initialized when it is defined, in a fashion similar to the initialization of an array. Assume the following structure declaration exists in a program:

```
struct CityInfo
{
   string cityName;
   string state;
   long population;
   int distance;
};
```

A variable may then be defined with an initialization list, as shown in the following:

```
CityInfo location = { "Asheville", "NC", 50000, 28 };
```

This statement defines the variable location. The first value in the initialization list is assigned to the first declared member, the second value in the initialization list is assigned to the second member, and so on. The location variable is initialized in the following manner:

The string "Asheville" is assigned to location.cityName
The string "NC" is assigned to location.state
50000 is assigned to location.population
28 is assigned to location.distance

You do not have to provide initializers for all the members of a structure variable. For example, the following statement only initializes the cityName member of location:

```
CityInfo location = { "Tampa" };
```

The state, population, and distance members are left uninitialized. The following statement only initializes the cityName and state members, while leaving population and distance uninitialized:

```
CityInfo location = { "Atlanta", "GA" };
```

If you leave a structure member uninitialized, you must leave all the members that follow it uninitialized as well. C++ does not provide a way to skip members in a structure. For example, the following statement, which attempts to skip the initialization of the population member, is not legal:

```
CityInfo location = { "Knoxville", "TN", , 90 }; // Illegal!
```

Program 3 demonstrates the use of partially initialized structure variables.

## Program 3

```cpp
// This program demonstrates partially initialized
// structure variables.
#include <iostream>
#include <string>
#include <iomanip>
using namespace std;

struct EmployeePay
{
    string name;         // Employee name
    int empNum;          // Employee number
    double payRate;      // Hourly pay rate
    double hours;        // Hours worked
    double grossPay;     // Gross pay
};

int main()
{
    EmployeePay employee1 = {"Betty Ross", 141, 18.75};
    EmployeePay employee2 = {"Jill Sandburg", 142, 17.50};

    cout << fixed << showpoint << setprecision(2);

    // Calculate pay for employee1
    cout << "Name: " << employee1.name << endl;
    cout << "Employee Number: " << employee1.empNum << endl;
    cout << "Enter the hours worked by this employee: ";
    cin >> employee1.hours;
    employee1.grossPay = employee1.hours * employee1.payRate;
    cout << "Gross Pay: " << employee1.grossPay << endl << endl;

    // Calculate pay for employee2
    cout << "Name: " << employee2.name << endl;
    cout << "Employee Number: " << employee2.empNum << endl;
    cout << "Enter the hours worked by this employee: ";
    cin >> employee2.hours;
    employee2.grossPay = employee2.hours * employee2.payRate;
    cout << "Gross Pay: " << employee2.grossPay << endl;

    return 0;
}
```

### Program Output with Example Input Shown in Bold

```
Name: Betty Ross
Employee Number: 141
Enter the hours worked by this employee: 40 [Enter]
Gross Pay: 750.00

Name: Jill Sandburg
Employee Number: 142
Enter the hours worked by this employee: 20 [Enter]
Gross Pay: 350.00
```

It's important to note that you cannot initialize a structure member in the declaration of the structure. For instance, the following declaration is illegal:

```cpp
// Illegal structure declaration
struct CityInfo
{
string cityName = "Asheville"; // Error!
string state = "NC"; // Error!
long population = 50000; // Error!
int distance = 28; // Error!
};
```

Remember that a structure declaration doesn't actually create the member variables. It only declares what the structure "looks like." The member variables are created in memory when a structure variable is defined. Because no variables are created by the structure declaration, there's nothing that can be initialized there.

## Checkpoint

- 1. Write a structure declaration to hold the following data about a savings account:
  - Account Number (string object)
  - Account Balance (double)
  - Interest Rate (double)
  - Average Monthly Balance (double)

- 2. Write a definition statement for a variable of the structure you declared in Question 1. Initialize the members with the following data:
  - Account Number: ACZ42137-B12-7
  - Account Balance: $4512.59
  - Interest Rate: 4%
  - Average Monthly Balance: $4217.07

- 3. The following program skeleton, when complete, asks the user to enter these data about his or her favorite movie:
  - Name of movie
  - Name of the movie's director
  - Name of the movie's producer
  - The year the movie was released
  Complete the program by declaring the structure that holds this data, defining a structure variable, and writing the individual statements necessary.

```cpp
#include <iostream>
using namespace std;
// Write the structure declaration here to hold the movie data.
int main()
{
   // Define the structure variable here.
   cout << "Enter the following data about your\n";
   cout << "favorite movie.\n";
   cout << "Name: ";
   // Write a statement here that lets the user enter the
   // name of a favorite movie. Store the name in the
   // structure variable.
   cout << "Director: ";
   // Write a statement here that lets the user enter the
   // name of the movie's director. Store the name in the
   // structure variable.
}
```
