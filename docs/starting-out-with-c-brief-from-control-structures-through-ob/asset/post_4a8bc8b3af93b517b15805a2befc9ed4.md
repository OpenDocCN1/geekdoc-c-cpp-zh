
```cpp
int main()
{
   // personName is a Name structure variable
   Name personName;

   // Get the first name.
   cout << "Enter your first name: ";
   cin >> personName.first;

   // Get the middle name.
   cout << "Enter your middle name: ";
   cin >> personName.middle;

   // Get the last name.
   cout << "Enter your last name: ";
   cin >> personName.last;

   // Assemble the full name.
   strcpy(personName.full, personName.first);
   strcat(personName.full, " ");
   strcat(personName.full, personName.middle);
   strcat(personName.full, " ");
   strcat(personName.full, personName.last);

   // Display the full name.
   cout << "\\nYour full name is " << personName.full << endl;
   return 0;
}
```

> Program Output with Example Input Shown in Bold
> Enter your first name: Josephine [Enter]
> Enter your middle name: Yvonne [Enter]
> Enter your last name: Smith [Enter]
> Your full name is Josephine Yvonne Smith

## 11.4 Initializing a Structure

CONCEPT: The members of a structure variable may be initialized with starting values when the structure variable is defined.

A structure variable may be initialized when it is defined, in a fashion similar to the initialization of an array. Assume the following structure declaration exists in a program:

```cpp
struct CityInfo
{
    char cityName[30];
    char state[3];
    long population;
    int distance;
};
```

A variable may then be defined with an initialization list, as shown in the following:

```cpp
CityInfo location = {"Asheville", "NC", 50000, 28};
```

This statement defines the variable location. The first value in the initialization list is assigned to the first declared member, the second value in the initialization list is assigned to the second member, and so on. The second variable is initialized in the following manner:

- The string "Asheville" is assigned to location.cityName
- The string "NC" is assigned to location.state
- 50000 is assigned to location.population
- 28 is assigned to location.distance

You do not have to provide initializers for all the members of a structure variable. For example, the following statement only initializes the cityName member of location:

```cpp
CityInfo location = {"Tampa"};
```

The state, population, and distance members are left uninitialized. The following statement only initializes the cityName and state members, while leaving population and distance uninitialized:

```cpp
CityInfo location = {"Atlanta", "GA"};
```

If you leave a structure member uninitialized, you must leave all the members that follow it uninitialized as well. C++ does not provide a way to skip members in a structure. For example, the following statement, which attempts to skip the initialization of the population member, is not legal:

```cpp
CityInfo location = {"Knoxville", "TN", , 90}; // Illegal!
```

Program 11-4 demonstrates the use of partially initialized structure variables.

```cpp
Program 11-4
1 // This program demonstrates partially initialized
2 // structure variables.
3 #include <iostream>
4 #include <iomanip>
5 using namespace std;
6
7 const int LENGTH = 25; // Array size
```

```cpp
struct EmployeePay
{
   char name[LENGTH]; // Employee name
   int empNum; // Employee number
   double payRate; // Hourly pay rate
   double hours; // Hours worked
   double grossPay; // Gross pay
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

Program Output with Example Input Shown in Bold
Name: Betty Ross
Employee Number: 141
Enter the hours worked by this employee: 40 [Enter]
Gross Pay: 750.00

Name: Jill Sandburg
Employee Number: 142
Enter the hours worked by this employee: 20 [Enter]
Gross Pay: 350.00

It's important to note that you cannot initialize a structure member in the declaration of the structure. For instance, the following declaration is illegal:

```cpp
// Illegal structure declaration
struct CityInfo
{
    char cityName[30] = "Asheville"; // Error!
    char state[3] = "NC"; // Error!
    long population = 50000; // Error!
    int distance = 28; // Error!
};
```

Remember that a structure declaration doesn't actually create the member variables. It only declares what the structure "looks like." The member variables are created in memory when a structure variable is defined. Because no variables are created by the structure declaration, there's nothing that can be initialized there.

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_627_0.png)

## Checkpoint

- 11.1 Write a structure declaration to hold the following data about a savings account:
  - Account Number (15-element character string)
  - Account Balance (double)
  - Interest Rate (double)
  - Average Monthly Balance (double)

- 11.2 Write a definition statement for a variable of the structure you declared in question 11.1. Initialize the members with the following data:
  - Account Number: ACZ42137-B12-7
  - Account Balance: $4512.59
  - Interest Rate: 4%
  - Average Monthly Balance: $4217.07

- 11.3 The following program skeleton, when complete, asks the user to enter these data about his or her favorite movie:
  - Name of movie
  - Name of the movie's director
  - Name of the movie producer
  - The year the movie was released
  Complete the program by declaring the structure that holds this data, defining a structure variable, and writing the individual statements necessary.

```cpp
#include <iostream>
using namespace std;

// Write structure declaration here to hold the movie data.

int main()
{
    // define the structure variable here.

    cout << "Enter the following data about your\n";
    cout << "favorite movie.\n";
    cout << "name: ";
    // Write a statement here that lets the user enter the
    // name of a favorite movie. Store the name in the
    // structure variable.
    cout << "director: ";
    // Write a statement here that lets the user enter the
    // name of the movie's director. Store the name in the
    // structure variable.
    cout << "producer: ";
    // Write a statement here that lets the user enter the
    // name of the movie's producer. Store the name in the
    // structure variable.
    cout << "Year of release: ";
    // Write a statement here that lets the user enter the
    // year the movie was released. Store the year in the
    // structure variable.
    cout << "Here is data on your favorite movie:\n";
    // Write statements here that display the data.
    // Just entered into the structure variable.

    return 0;
}
```

## 11.5 Arrays of Structures

CONCEPT: Arrays of structures can simplify some programming tasks.

In Chapter 7 you saw that data can be stored in two or more arrays, with a relationship established between the arrays through their subscripts. Because structures can hold several items of varying data types, a single array of structures can be used in place of several arrays of regular variables.

An array of structures is defined like any other array. Assume the following structure declaration exists in a program:

```cpp
struct BookInfo
{
   char title[50];
   char author[30];
   char publisher[25];
   double price;
};
```

The following statement defines an array, bookList, that has 20 elements. Each element is a BookInfo structure.

```cpp
BookInfo bookList[20];
```

Each element of the array may be accessed through a subscript. For example, bookList[0] is the first structure in the array, bookList[1] is the second, and so forth. To access a member of any element, simply place the dot operator and member name after
