
Remember that structure variables are actually made up of other variables known as members. Because deptHead is a PayRoll structure it contains the following members:

- empNumber, an int
- name, a string object
- hours, a double
- payRate, a double
- grossPay, a double

Figure 11-1 illustrates this.

![](img/cb50af9c16179642c9b2f83307a76847_624_0.png)

Just as it's possible to define multiple int or double variables, it's possible to define multiple structure variables in a program. The following statement defines three PayRoll variables: deptHead, foreman, and associate.

```
PayRoll deptHead, foreman, associate;
```

Figure 11-2 illustrates the existence of these three variables.

![](img/cb50af9c16179642c9b2f83307a76847_624_1.png)

Each of the variables defined in this example is a separate *instance* of the PayRoll structure and contains its own members. An instance of a structure is a variable that exists in memory. It contains within it all the members described in the structure declaration.

Although the structure variables in the example are separate, each contains members with the same name. (In the next section you’ll see how to access these members.) Here are some other examples of structure declarations and variable definitions:

```
struct Time
{
   int hour;
   int minutes;
   int seconds;
};

struct Date
{
   int day;
   int month;
   int year;
};

// Definition of the
// structure variable now.
Time now;

// Definition of the structure
// variable today.
Date today;
```

In review, there are typically two steps to implementing structures in a program:

- Create the structure declaration. This establishes the tag (or name) of the structure and a list of items that are members.
- Define variables (or instances) of the structure and use them in the program to hold data.

## 11.3 Accessing Structure Members

CONCEPT: The dot operator (.) allows you to access structure members in a program.

C++ provides the dot operator (a period) to access the individual members of a structure. Using our example of deptHead as a PayRoll structure variable, the following statement demonstrates how to access the empNumber member:

```
deptHead.empNumber = 475;
```

In this statement, the number 475 is assigned to the empNumber member of deptHead. The dot operator connects the name of the member variable with the name of the structure variable it belongs to. The following statements assign values to the empNumber members of the deptHead, foreman, and associate structure variables:

```
deptHead.empNumber = 475;
foreman.empNumber = 897;
associate.empNumber = 729;
```

With the dot operator you can use member variables just like regular variables. For example these statements display the contents of deptHead's members:

```
cout << deptHead.empNumber << endl;
cout << deptHead.name << endl;
cout << deptHead.hours << endl;
cout << deptHead.payRate << endl;
cout << deptHead.grossPay << endl;
```

Program 11-1 is a complete program that uses the PayRoll structure.

### Program 11-1

```
// This program demonstrates the use of structures.
#include <iostream>
#include <string>
#include <iomanip>
using namespace std;

struct PayRoll
{
   int empNumber; // Employee number
   string name; // Employee's name
   double hours; // Hours worked
   double payRate; // Hourly payRate
   double grossPay; // Gross pay
};

int main()
{
   PayRoll employee; // employee is a PayRoll structure.

   // Get the employee's number.
   cout << "Enter the employee's number: ";
   cin >> employee.empNumber;

   // Get the employee's name.
   cout << "Enter the employee's name: ";
   cin.ignore(); // To skip the remaining '\n' character
   getline(cin, employee.name);

   // Get the hours worked by the employee.
   cout << "How many hours did the employee work? ";
   cin >> employee.hours;

   // Get the employee's hourly pay rate.
   cout << "What is the employee's hourly payRate? ";
   cin >> employee.payRate;

   // Calculate the employee's gross pay.
   employee.grossPay = employee.hours * employee.payRate;

   // Display the employee data.
   cout << "Here is the employee's payroll data:\n";
   cout << "Name: " << employee.name << endl;
   cout << "Number: " << employee.empNumber << endl;
   cout << "Hours worked: " << employee.hours << endl;
   cout << "Hourly pay rate: " << employee.payRate << endl;
   cout << fixed << showpoint << setprecision(2);
   cout << "Gross Pay: $" << employee.grossPay << endl;
   return 0;
}
```

Program Output with Example Input Shown in Bold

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

> NOTE: Program 11-1 has the following call, in line 26, to cin's ignore member function:
> cin.ignore();
> Recall that the ignore function causes cin to ignore the next character in the input buffer. This is necessary for the getline function to work properly in the program.

> NOTE: The contents of a structure variable cannot be displayed by passing the entire variable to cout. For example, assuming employee is a PayRoll structure variable, the following statement will not work:
> cout << employee << endl; // Will not work!
> Instead, each member must be separately passed to cout.

As you can see from Program 11-1, structure members that are of a primitive data type can be used with cin, cout, mathematical statements, and any operation that can be performed with regular variables. The only difference is that the structure variable name and the dot operator must precede the name of a member. Program 11-2 shows the member of a structure variable being passed to the pow function.

### Program 11-2

```
1 // This program stores data about a circle in a structure.
2
3 #include <iostream>
4 #include <cmath> // For the pow function
5 #include <iomanip>
6 using namespace std;
7
8 // Constant for pi.
9 const double PI = 3.14159;
10
11 // Structure declaration
12 struct Circle
13 {
14 double radius; // A circle's radius
15 double diameter; // A circle's diameter
16 double area; // A circle's area
17 };
18
19 int main()
20 {
21 Circle c; // Define a structure variable
22
23 // Get the circle's diameter.
24 cout << "Enter the diameter of a circle: ";
25 cin >> c.diameter;
26
27 // Calculate the circle's radius.
28 c.radius = c.diameter / 2;
29
30 // Calculate the circle's area.
31 c.area = PI * pow(c.radius, 2.0);
32
33 // Display the circle data.
34 cout << fixed << showpoint << setprecision(2);
35 cout << "The radius and area of the circle are:\n";
36 cout << "Radius: " << c.radius << endl;
37 cout << "Area: " << c.area << endl;
38 return 0;
39 }
```

Program Output with Example Input Shown in Bold

Enter the diameter of a circle: 10 [Enter]
The radius and area of the circle are:
Radius: 5
Area: 78.54

### Comparing Structure Variables

You cannot perform comparison operations directly on structure variables. For example, assume circle1 and circle2 are Circle structure variables. The following statement will cause an error.

```
if (circle1 == circle2) // Error!
```

In order to compare two structures, you must compare the individual members, as shown in the following code.

```
if (circle1.radius == circle2.radius &&
    circle1.diameter == circle2.diameter &&
    circle1.area == circle2.area)
```

## 11.4 Initializing a Structure

CONCEPT: The members of a structure variable may be initialized with starting values when the structure variable is defined.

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
CityInfo location = {"Asheville", "NC", 50000, 28};
```

This statement defines the variable location. The first value in the initialization list is assigned to the first declared member, the second value in the initialization list is assigned to the second member, and so on. The structure variable is initialized in the following manner:

- The string “Asheville” is assigned to location.cityName
- The string “NC” is assigned to location.state
- 50000 is assigned to location.population
- 28 is assigned to location.distance

You do not have to provide initializers for all the members of a structure variable. For example, the following statement only initializes the cityName member of location:

```
CityInfo location = {"Tampa"};
```
