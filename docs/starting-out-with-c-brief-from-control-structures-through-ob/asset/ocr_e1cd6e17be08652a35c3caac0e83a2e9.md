The tag is the name of the structure. As you will see later, it's used like a data type name. The variable declarations that appear inside the braces declare members of the structure. Here is an example of a structure declaration that holds the payroll data listed in Table 11-2:

```
const int SIZE = 25; // Array size

struct PayRoll
{
   int empNumber; // Employee number
   char name[SIZE]; // Employee's name
   double hours; // Hours worked
   double payRate; // Hourly rate
   double grossPay; // Gross pay
};
```

This declaration declares a structure named PayRoll. The structure has five members: empNumber, name, hours, payRate, and grossPay.

WARNING! Notice that a semicolon is required after the closing brace of the structure declaration.

NOTE: In this text we begin the names of structure tags with an uppercase letter. Later you will see the same convention used with unions. This visually differentiates these names from the names of variables.

NOTE: The structure declaration shown contains three double members, each declared on a separate line. The three could also have been declared on the same line, as

```
const int SIZE = 25;

struct PayRoll
{
   int empNumber;
   char name[SIZE];
   double hours, payRate, grossPay;
};
```

Many programmers prefer to place each member declaration on a separate line, however, for increased readability.

It's important to note that the structure declaration in our example does not define a variable. It simply tells the compiler what a PayRoll structure is made of. In essence, it creates a new data type named PayRoll. You can define variables of this type with simple definition statements, just as you would with any other data type. For example, the following statement defines a variable named deptHead:

```
PayRoll deptHead;
```