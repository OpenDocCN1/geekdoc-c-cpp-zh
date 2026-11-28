Each is an instance of a `Payroll` structure, with its own memory allocated to hold its member data. Notice that although the three structure variables have *distinct* names, each contains members with the *same* name. Figure 7.6 illustrates this.

# Figure 7-6

![](bbox=[0.166, 0.196, 0.833, 0.323])

# Accessing Structure Members

![](bbox=[0.07, 0.383, 0.133, 0.473])

Members of a structure are accessed just like public members of a class, with the dot operator. However, the data members of a class are normally private and must be accessed through functions. Because structure data members are public, they are accessed directly and can be used like regular variables. The following statements assign values to the `empNumber` member of each of the `Payroll` variables we created.

```
```cpp
deptHead.empNumber = 475;
foreman.empNumber = 897;
associate.empNumber = 729;
```
```

And the following statements display the contents of all the `deptHead`'s members.

```
```cpp
cout << deptHead.empNumber << endl;
cout << deptHead.name << endl;
cout << deptHead.hours << endl;
cout << deptHead.payRate << endl;
cout << deptHead.grossPay << endl;
```
```

Program 7-13 is a complete program that uses the `PayRoll` structure. Notice how the individual structure members are used just like regular variables in `cin` statements, in `cout` statements, and in mathematical operations.

# Program 7-13

```
```cpp
// This program demonstrates the use of a structure.
#include <iostream>
#include <iomanip>
#include <string>
using namespace std;
```
```