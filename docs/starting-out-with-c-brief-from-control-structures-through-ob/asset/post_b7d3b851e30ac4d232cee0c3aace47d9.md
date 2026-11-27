
The data type of deptHead is the PayRoll structure. The structure tag, PayRoll, is listed before the variable name just as the word int or double would be listed to define variables of those types.

Remember that structure variables are actually made up of other variables known as members. Because deptHead is a PayRoll structure it contains the following members:

- empNumber, an int
- name, a 25-element character array
- hours, a double
- payRate, a double
- grossPay, a double

Figure 11-1 illustrates this.

### Figure 11-1

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_618_0.png)

Just as it's possible to define multiple int or double variables, it's possible to define multiple structure variables in a program. The following statement defines three PayRoll variables: deptHead, foreman, and associate:

```
PayRoll deptHead, foreman, associate;
```

Figure 11-2 illustrates the existence of these three variables.

### Figure 11-2

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_618_1.png)

Each of the variables defined in this example is a separate instance of the PayRoll structure and contains its own members. An instance of a structure is a variable that exists in memory. It contains within it all the members described in the structure declaration.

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

// Definition of the structure variable now.
Time now;

// Definition of the structure variable today.
Date today;
```

In review, there are typically two steps to implementing structures in a program:

- Create the structure declaration. This establishes the tag (or name) of the structure and a list of items that are members.
- Define variables (or instances) of the structure and use them in the program to hold data.

## 11.3 Accessing Structure Members

> CONCEPT: The dot operator (.) allows you to access structure members in a program.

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
1 // This program demonstrates the use of structures.
2
3 #include <iostream>
4 #include <iomanip>
5 using namespace std;
6
7 const int SIZE = 25; // Array size
8
9 struct PayRoll
10 {
11 int empNumber; // Employee number
12 char name[SIZE]; // Employee's name
13 double hours; // Hours worked
14 double payRate; // Hourly pay rate
15 double grossPay; // Gross pay
16 };
17
18 int main()
19 {
20 PayRoll employee; // employee is a PayRoll structure.
21
22 // Get the employee's number.
23 cout << "Enter the employee's number: ";
24 cin >> employee.empNumber;
25
26 // Get the employee's name.
27 cout << "Enter the employee's name: ";
28 cin.ignore(); // To skip the remaining '\n' character
29 cin.getline(employee.name, SIZE);
30
31 // Get the hours worked by the employee.
32 cout << "How many hours did the employee work? ";
33 cin >> employee.hours;
34
35 // Get the employee's hourly pay rate.
36 cout << "What is the employee's hourly pay rate: ";
37 cin >> employee.payRate;
38
39 // Calculate the employee's gross pay.
40 employee.grossPay = employee.hours * employee.payRate;
// Display the employee data.
cout << "Here is the employee's payroll data:\n";
cout << "Name: " << employee.name << endl;
cout << "Number: " << employee.empNumber << endl;
cout << "Hours worked: " << employee.hours << endl;
cout << "Hourly pay rate: " << employee.payRate << endl;
cout << fixed << showpoint << setprecision(2);
cout << "Gross pay: $" << employee.grossPay << endl;
return 0;
}
```

### Program Output with Example Input Shown in Bold

Enter the employee's number: 489 [Enter]
Enter the employee's name: Jill Smith [Enter]
How many hours did the employee work? 40 [Enter]
What is the employee's hourly pay rate: 20 [Enter]
Here is the employee's payroll data:
Name: Jill Smith
Number: 489
Hours worked: 40
Hourly pay rate: 20
Gross pay: $800.00

**NOTE:** Program 11-1 has the following call, in line 27, to cin's ignore member function:
cin.ignore();
Recall that the ignore function causes cin to ignore the next character in the input buffer. This is necessary for the cin.getline statement to work properly in the program.

**NOTE:** The contents of a structure variable cannot be displayed by passing the entire variable to cout. For example, assuming employee is a PayRoll structure variable, the following statement will not work:
cout << employee << endl; // Will not work!
Instead, each member must be separately passed to cout.

As you can see from Program 11-1, structure members that are of a primitive data type can be used with cin, cout, mathematical statements, and any operation that can be performed with regular variables. The only difference is that the structure variable name and the dot operator must precede the name of a member. Program 11-2 shows the member of a structure variable being passed to the pow function.

### Program 11-2

```
// This program stores data about a circle in a structure.
#include <iostream>
#include <cmath> // For the pow function
#include <iomanip>
using namespace std;

// Constant for pi
const double PI = 3.14159;

// Structure declaration
struct Circle
{
   double radius;   // A circle's radius
   double diameter; // A circle's diameter
   double area;     // A circle's area
};

int main()
{
   Circle c;        // Define a structure variable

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

### Program Output with Example Input Shown in Bold

Enter the diameter of a circle: 10 [Enter]
The radius and area of the circle are:
Radius: 5
Area: 78.54

### Comparing Structure Variables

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

### Strings as Structure Members

When a character array is a structure member, you can use the same string manipulation techniques with it as you would with any other character array. For example, assume product.description is a character array. The following statement copies into it the string “19-inch television”:

```
strcpy(product.description, "19-inch television");
```

Also, assume that product.partNum is a 15-element character array. The following statement reads into it a line of input:

```
cin.getline(product.partNum, 15);
```

Program 11-3 demonstrates the use of a structure containing string data.

### Program 11-3

```
1 // This program uses a structure to hold someone's first,
2 // middle, and last name.
3
4 #include <iostream>
5 #include <cstring>
6 using namespace std;
7
8 // Constants for array lengths
9 const int LENGTH = 15;
10 const int FULL_LENGTH = 45;
11
12 struct Name
13 {
14 char first[LENGTH]; // To hold the first name
15 char middle[LENGTH]; // To hold the middle name
16 char last[LENGTH]; // To hold the last name
17 char full[FULL_LENGTH]; // To hold the full name
18 };
```
