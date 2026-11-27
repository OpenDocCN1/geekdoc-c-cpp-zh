
upper = toUpper(lo);

The `toUpper` function is used to get the uppercase equivalent of the values in the parameters `l` and `u`. These uppercase values are copied into the private member variables `lower` and `upper`. These mark the lower and upper ends of the valid range of characters.

Here's an example of how to create an object of the `CharRange` class:

```
CharRange input('A', 'D');
```

This statement creates a `CharRange` object named `input`. The object allows the user to enter a character in the ranges 'A' through 'D' and 'a' through 'd' (valid characters are A, B, C, D, a, b, c, and d).

Accepting and validating input is done by the `getChar` member function whose source code is found in lines 21 through 38. This function reads a character from the keyboard and converts it to uppercase, and validates it. If the character is outside the range specified by the `lower` and `upper` variables, whose values were passed to the constructor when the `CharRange` object was created, an error message is displayed and another character is read.

NOTE: As mentioned before, in general it is best to avoid using input and output statements in class member functions. This, however, is a class specifically designed to perform input and output.

Program 7-13 is a simple program that demonstrates the `CharRange` class. (This class will be used again later in other programs.)

## Program 7-13

```
// This program uses the charArray class and demonstrates its
// capabilities. This file should be combined into a project
// that includes charArray.h and charArray.cpp files.
// Gaddis, Chapter 9, Problem 14
// Modified by:
// Date:

#include <iostream>
using namespace std;

int main()
{
    char ch;

    // Hold user input
    CharArray input("J", "KR");    // Create a CharArray object named
                                   // input. The valid characters entered
                                   // characters are in the range J - N

    // Prompt the user to enter a letter
    cout << "Enter any of the characters J, K, R, S, or N.\n";
    cout << "Typing 'b' will stop this program.\n\n";

    // Call an input member function to accept the user input and
    // validate it before returning it to be assigned to variable ch
    ch = input.getLetter(ch);

    // Continue allowing letters to be entered until an 'N' is input
    while (ch != 'N')
    {
        cout << "You entered " << ch << endl << endl;
    }

    ch = input.getLetter(ch);

    cout << "\n";
    return 0;
}
```

Program Output with Example Input Shown in Bold

Enter any of the characters J, K, R, S, or N.
Typing 'b' will stop this program.
[Enter]
You entered J
[Enter]
You entered K
[Enter]
You entered S
[Enter]
You entered N
[Enter]

## 7.13 Structures

CONCEPT: C++ allows a set of variables to be combined together into a single unit called a structure.

A structure is a programmer-defined data type that can hold many different data values. In the past, before the use of object-oriented programming became common, programmers typically used these to group logically connected data together into a single unit. Once a structure type is declared and its data members identified, multiple variables of that type can be created. Just as multiple objects can be created for the same class.

Although structures are less commonly used today, it is important that you know what they are and how to use them. Not only may you encounter them in older programs, but there are actually some instances in which classes will not work and you must use structures. You will see an example of this later in this chapter.

The way a structure is declared is similar to the way a class is declared, with the following differences:

- The key word struct is used instead of the key word class.
- Although structures can include member functions, they rarely do. So normally a structure declaration only declares member variables.
- Structure declarations normally do not include the access specifiers public or private. Unlike class members, which are private by default, members of a structure default to being public. Programmers normally want them to remain public, and simply use the default.

Here is an example of a declaration for a structure

that bundles together five variables holding payroll data for an employee. The name of this particular structure is Payroll. Notice that it begins with a capital letter. The convention is to begin structure names, just like class names, with an uppercase letter. Notice also that, like a class declaration, there must be a semicolon after the closing brace of the declaration.

```
var Payroll:
    name: empname;
    idnumber: integer;
    hours: real;
    hourlyrate: real;
;
```

Just as a class declaration is not instantiated until objects of the class are created, a structure declaration does not create any instances of the data type. The structure declaration in our example simply tells the compiler what a Payroll structure looks like. It in essence creates a new data type named Payroll.

You define variables that are payroll structures the way you define any variable, by first listing the data type, and then the variable name. The following definition creates three variables that are payroll structures.

```
Payroll defined, from, associate;
```

Each is an instance of a payroll structure with its own memory allocated to hold its member data. Notice that although the three structure variables have distinct names, each contains members with the same name. Figure 7-6 illustrates this.

### Figure 7-6

```
employee
{
name
hours
payrate
grosspay
}
```

```
freeman
{
name
hours
payrate
grosspay
}
```

```
associate
{
name
hours
payrate
grosspay
}
```

### Accessing Structure Members

![](img/c9f24889fd2f47832bbfd58a740f2229_722_0.png)

### Creating and Using Structures

Members of a structure are accessed just like public members of a class, with the dot operator. However, the dot operator can only be used with structure variables and must be accessed through functions. Because structure data members are public, they are accessed directly and can be used like regular variables. The following statements assign values to the `employee` member of each of the `payroll` variables we created:

```
display.employee = 476;
freeman.employee = 897;
associate.employee = 728;
```

And the following statements display the contents of all the `employee` members.

```
cout << display.employee << endl;
cout << freeman.employee << endl;
cout << associate.employee << endl;
cout << display.grosspay << endl;
cout << associate.grosspay << endl;
```

Program 7-14 is a complete program that uses the `Payroll` structure. Notice how the individual structure members are used just like regular variables in cin statements, in cout statements, and in mathematical operations.

### Program 7-14

```cpp
// This program demonstrates the use of a structure.
#include <iostream>
#include <iomanip>
#include <cstring>
using namespace std;

struct Payroll
{
   int empNumber;      // Employee number
   string name;        // Employee name
   double hours;       // Hours worked
   double payRate;     // Hourly pay rate
};

int main()
{
   Payroll employee;   // Employee is a Payroll structure
   double grossPay;    // Gross amount the employee earned this week

   // Get the employee's data.
   cout << "Enter the employee's number: ";
   cin >> employee.empNumber;
   cin.ignore();       // Skip the 'newline' character left in the input buffer
   cout << "Enter the employee's name: ";
   getline(cin, employee.name);
   cout << "How many hours did the employee work? ";
   cin >> employee.hours;
   cout << "What is the employee's hourly pay rate? ";
   cin >> employee.payRate;
   return 0;
}
```

```
cout << "employee's hourly pay rate: ";
cin >> employee.payRate;

// Calculate the employee's gross pay
grossPay = employee.hours * employee.payRate;

// Display the results
cout << "Here is the employee's payroll data:\n";
cout << "Name: " << employee.name << endl;
cout << "Employee Number: " << employee.empNumber << endl;
cout << "Hours worked: " << employee.hours << endl;
cout << "Hourly pay rate: " << employee.payRate << endl;
cout << "Gross Pay: $" << grossPay << endl;
return 0;
}
```

Program Output with Example Input Shown in Bold
Enter the employee's name: 234JMark[Enter]
Enter the employee's number: 12345[Enter]
Hours worked this week: 40[Enter]
Employee's hourly pay rate: 12.50[Enter]
Here is the employee's payroll data:
Name: Mark
Employee number: 234J
Hours worked: 40.0
Hourly pay rate: 12.5
Gross pay: 500.00

In Program 7.14 the variable employee is defined in line 17 to be an instance of a Payroll structure. Its five data members can then be accessed with the dot operator through the name of the variable. For example, in line 22 the following statement reads a value into the variable's employee member:

```
cin >> employee.hours; // Correct
```

It would have been wrong to try to access this member through the name of the structure type.

```
cin >> Payroll.hours; // Wrong!
```

### Displaying and Comparing Structure Variables

In Program 7.14 each member of the employee
