
For example, suppose a program is created to simulate a 12-hour clock. The program could contain three ADTs: Hours, Minutes, and Seconds. The range of values for the Hours data type would be the integers 1 through 12. The range of values for the Minutes and Seconds data types would be 0 through 59. If an Hours object is set to 12 and then incremented, it will then take on the value 1. Likewise if a Minutes object or a Seconds object is set to 59 and then incremented, it will take on the value 0.

Abstract data types often combine several values. In the clock program, the Hours, Minutes, and Seconds objects could be combined to form a single Clock object. In this chapter you will learn how to combine variables of primitive data types to form your own data structures, or ADTs.

## Focus on Software Engineering: Combining Data into Structures

CONCEPT: C++ allows you to group several variables together into a single item known as a structure.

So far you've written programs that keep data in individual variables. If you need to group items together, C++ allows you to create arrays. The limitation of arrays, however, is that all the elements must be of the same data type. Sometimes a relationship exists between items of different types. For example, a payroll system might keep the variables shown in Table 2. These variables hold data for a single employee.

| Variable Definition | Data Held |
| :--- | :--- |
| `int empNumber;` | Employee number |
| `string name;` | Employee's name |
| `double hours;` | Hours worked |
| `double payRate;` | Hourly pay rate |
| `double grossPay;` | Gross pay |

All of the variables listed in Table 2 are related because they can hold data about the same employee. Their definition statements, though, do not make it clear that they belong together. To create a relationship between variables, C++ gives you the ability to package them together into a structure.

Before a structure can be used, it must be declared. Here is the general format of a structure declaration:

```
struct tag
{
    variable declaration;
    // ... more declarations
    // may follow...
};
```

The tag is the name of the structure. As you will see later, it's used like a data type name. The variable declarations that appear inside the braces declare members of the structure. Here is an example of a structure declaration that holds the payroll data listed in Table 2:

```
struct PayRoll
{
    int empNumber;      // Employee number
    string name;        // Employee's name
    double hours;       // Hours worked
    double payRate;     // Hourly pay rate
    double grossPay;    // Gross pay
};
```

This declaration declares a structure named PayRoll. The structure has five members: empNumber, name, hours, payRate, and grossPay.

> WARNING! Notice that a semicolon is required after the closing brace of the structure declaration.

> NOTE: In this text we begin the names of structure tags with an uppercase letter. Later you will see the same convention used with unions. This visually differentiates these names from the names of variables.

> NOTE: The structure declaration shown contains three double members, each declared on a separate line. The three could also have been declared on the same line, as
>
> struct PayRoll
> {
>     int empNumber;
>     string name;
>     double hours, payRate, grossPay;
> };
>
> Many programmers prefer to place each member declaration on a separate line, however, for increased readability.

It's important to note that the structure declaration in our example does not define a variable. It simply tells the compiler what a PayRoll structure is made of. In essence, it creates a new data type named PayRoll. You can define variables of this type with simple definition statements, just as you would with any other data type. For example, the following statement defines a variable named deptHead:

```
PayRoll deptHead;
```

The data type of deptHead is the PayRoll structure. The structure tag, PayRoll, is listed before the variable name just as the word int or double would be listed to define variables of those types.

Remember that structure variables are actually made up of other variables known as members. Because deptHead is a PayRoll structure it contains the following members:

- empNumber, an int
- name, a string object
- hours, a double
- payRate, a double
- grossPay, a double

Figure 1 illustrates this.

![](img/ea048bc65e8ee21d98a0fbb890f80641_606_0.png)

Just as it's possible to define multiple int or double variables, it's possible to define multiple structure variables in a program. The following statement defines three PayRoll variables: deptHead, foreman, and associate:

```
PayRoll deptHead, foreman, associate;
```

Figure 2 illustrates the existence of these three variables.

![](img/ea048bc65e8ee21d98a0fbb890f80641_606_1.png)

Each of the variables defined in this example is a separate *instance* of the PayRoll structure and contains its own members. An instance of a structure is a variable that exists in memory. It contains within it all the members described in the structure declaration.

Although the structure variables in the example are separate, each contains members with the same name. (In the next section you’ll see how to access these members.) Here are some other examples of structure declarations and variable definitions:

```
struct Time
{
   int hour;
   int minutes;
   int seconds;
};

// Definition of the
// structure variable now.
Time now;

struct Date
{
   int day;
   int month;
   int year;
};

// Definition of the structure
// variable today.
Date today;
```

In review, there are typically two steps to implementing structures in a program:

- Create the structure declaration. This establishes the tag (or name) of the structure and a list of items that are members.
- Define variables (or instances) of the structure and use them in the program to hold data.

## Accessing Structure Members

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

With the dot operator you can use member variables just like regular variables. For example these statements display the contents of deptHead’s members:

```
cout << deptHead.empNumber << endl;
cout << deptHead.name << endl;
cout << deptHead.hours << endl;
cout << deptHead.payRate << endl;
cout << deptHead.grossPay << endl;
```

Program 1 is a complete program that uses the PayRoll structure.

## Program 1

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
   double payRate; // Hourly pay rate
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
   cout << "Here is the employee's payroll data\n";
   cout << "Name: " << employee.name << endl;
   cout << "Number: " << employee.empNumber << endl;
   cout << "Hours worked: " << employee.hours << endl;
   cout << "Hourly payRate: " << employee.payRate << endl;
   cout << fixed << showpoint << setprecision(2);
   cout << "Gross Pay: $" << employee.grossPay << endl;

   return 0;
}
```

(program output continues)
