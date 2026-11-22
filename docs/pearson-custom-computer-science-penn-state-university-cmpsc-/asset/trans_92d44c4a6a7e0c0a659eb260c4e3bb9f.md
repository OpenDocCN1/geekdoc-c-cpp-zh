

cout << "Producer: ";
// Write a statement here that lets the user enter the
// name of the movie's producer. Store the name in the
// structure variable.
cout << "Year of release: ";
// Write a statement here that lets the user enter the
// year the movie was released. Store the year in the
// structure variable.
cout << "Here is data on your favorite movie.\n";
// Write statements here that display data.
// just entered into the structure variable.
return 0;
}

## 结构数组

**CONCEPT:** Arrays of structures can simplify some programming tasks.

Data can be stored in two or more arrays, with a relationship established between the arrays through their subscripts. Because structures can hold several items of varying data types, a single array of structures can be used in place of several arrays of regular variables.

An array of structures is defined like any other array. Assume the following structure declaration exists in a program:

```
struct BookInfo
{
    string title;
    string author;
    string publisher;
    double price;
};
```

The following statement defines an array, bookList, that has 20 elements. Each element is a BookInfo structure.

```
BookInfo bookList[20];
```

Each element of the array may be accessed through a subscript. For example, bookList[0] is the first structure in the array, bookList[1] is the second, and so forth. To access a member of any element, simply place the dot operator and member name after the subscript. For example, the following expression refers to the title member of bookList[5]:

```
bookList[5].title
```

The following loop steps through the array, displaying the data stored in each element:

```
for (int index = 0; index < 20; index++)
{
    cout << bookList[index].title << endl;
    cout << bookList[index].author << endl;
    cout << bookList[index].publisher << endl;
    cout << bookList[index].price << endl << endl;
}
```

Program 4 calculates and displays payroll data for three employees. It uses a single array of structures.

### Program 4

```
// This program uses an array of structures.
#include <iostream>
#include <iomanip>
using namespace std;

struct PayInfo
{
    int hours; // Hours worked
    double payRate; // Hourly pay rate
};

int main()
{
    const int NUM_WORKERS = 3; // Number of workers
    PayInfo workers[NUM_WORKERS]; // Array of structures
    int index; // Loop counter

    // Get employee pay data.
    cout << "Enter the hours worked by " << NUM_WORKERS
<< " employees and their hourly rates.\n";

    for (index = 0; index < NUM_WORKERS; index++)
    {
        // Get the hours worked by an employee.
        cout << "Hours worked by employee #" << (index + 1);
        cout << ": ";
        cin >> workers[index].hours;

        // Get the employee's hourly pay rate.
        cout << "Hourly pay rate for employee #";
        cout << (index + 1) << ": ";
        cin >> workers[index].payRate;
        cout << endl;
    }

    // Display each employee's gross pay.
    cout << "Here is the gross pay for each employee:\n";
    cout << fixed << showpoint << setprecision(2);
    for (index = 0; index < NUM_WORKERS; index++)
    {
        double gross;
        gross = workers[index].hours * workers[index].payRate;
        cout << "Employee #" << (index + 1);
        cout << ": $" << gross << endl;
    }

    return 0;
}
```

### Program Output with Example Input Shown In Bold

```
Enter the hours worked by 3 employees and their hourly rates.
Hours worked by employee #1: 10 [Enter]
Hourly pay rate for employee #1: 9.75 [Enter]
Hours worked by employee #2: 20 [Enter]
Hourly pay rate for employee #2: 10.00 [Enter]
Hours worked by employee #3: 40 [Enter]
Hourly pay rate for employee #3: 20.00 [Enter]
Here is the gross pay for each employee:
Employee #1: $97.50
Employee #2: $200.00
Employee #3: $800.00
```

### Initializing a Structure Array

To initialize a structure array, simply provide an initialization list for one or more of the elements. For example, the array in Program 4 could have been initialized as follows:

```
PayInfo workers[NUM_WORKERS] = {
    {10, 9.75 },
    {15, 8.62 },
    {20, 10.50 },
    {40, 18.75 },
    {40, 15.65}
};
```

As in all single-dimensional arrays, you can initialize all or part of the elements in an array of structures, as long as you do not skip elements.

## Focus on Software Engineering: Nested Structures

CONCEPT: It's possible for a structure variable to be a member of another structure variable.

Sometimes it's helpful to nest structures inside other structures. For example, consider the following structure declarations:

```
struct Costs
{
    double wholesale;
    double retail;
};

struct Item
{
    string partNum;
    string description;
    Costs pricing;
};
```

The Costs structure has two members: wholesale and retail, both doubles. Notice that the third member of the Item structure, pricing, is a Costs structure. Assume the variable widget is defined as follows:

```
Item widget;
```

The following statements show examples of accessing members of the pricing variable, which is inside widget:

```
widget.pricing.wholesale = 100.0;
widget.pricing.retail = 150.0;
```

Program 5 gives a more elaborate illustration of nested structures.

### Program 5

```
// This program uses nested structures.
#include <iostream>
#include <string>
using namespace std;

// The Date structure holds data about a date.
struct Date
{
   int month;
   int day;
   int year;
};

// The Place structure holds a physical address.
struct Place
{
   string streetAddress;
   string city;
   string state;
   string zip;
};

// The EmployeeInfo structure holds an employee's data.
struct EmployeeInfo
{
   string name;
   int employeeNumber;
   Date birthDate;        // Nested structure
   Place residence;       // Nested structure
};

int main()
{
   // Define a structure variable to hold info about the manager.
   EmployeeInfo manager;
```

Structured Data

```
// Get the manager's name and employee number
cout << "Enter the manager's name: ";
getline(cin, manager.name);
cout << "Enter the manager's employee number: ";
cin >> manager.employeeNumber;

// Get the manager's birth date
cout << "Now enter the manager's date of birth.\n";
cout << "Month (up to 2 digits): ";
cin >> manager.birthDate.month;
cout << "Day (up to 2 digits): ";
cin >> manager.birthDate.day;
cout << "Year: ";
cin >> manager.birthDate.year;
cin.ignore(); // Skip the remaining newline character

// Get the manager's residence information
cout << "Enter the manager's street address: ";
getline(cin, manager.residence.address);
cout << "City: ";
getline(cin, manager.residence.city);
cout << "State: ";
getline(cin, manager.residence.state);
cout << "ZIP Code: ";
getline(cin, manager.residence.zip);

// Display the information just entered
cout << "\nHere is the manager's information:\n";
cout << "Name: " << endl;
cout << "Employee number: " << manager.employeeNumber << endl;
cout << "Date of birth: ";
cout << manager.birthDate.month << "-";
cout << manager.birthDate.day << "-";
cout << manager.birthDate.year << endl;
cout << "Place of residence:\n";
cout << manager.residence.address << endl;
cout << manager.residence.city << ", ";
cout << manager.residence.state << " ";
cout << manager.residence.zip << endl;

return 0;
}
```

### Program Output with Example Input Shown In Bold

Enter the manager's name: John Smith [Enter]
Enter the manager's employee number: 789 [Enter]
Now enter the manager's date of birth.
Month (up to 2 digits): 10 [Enter]
Day (up to 2 digits): 14 [Enter]
Year: 1970 [Enter]
Enter the manager's street address: 190 Disk Drive [Enter]
City: Redmond [Enter]
(program output continues)

```
Program 5
(continued)
State: WA [Enter]
ZIP Code: 98052 [Enter]
Here is the manager's information:
John Smith
Employee number 789
Date of birth: 10-14-1970
Place of residence:
190 Disk Drive
Redmond, WA 98052
```

## Checkpoint

For Questions 4–7 below, assume the Product structure is declared as follows:

```
struct Product
{
   string description; // Product description
   int partNum; // Part number
   double cost; // Product cost
};
```

- 4 Write a definition for an array of 100 Product structures. Do not initialize the array.
- 5 Write a loop that will step through the entire array you defined in Question 4, setting all the product descriptions to an empty string, all part numbers to zero, and all costs to zero.
- 6 Write the statements that will store the following data in the first element of the array you defined in Question 4:
  - Description: Claw hammer
  - Part Number: 547
  - Part Cost: $8.29
- 7 Write a loop that will display the contents of the entire array you created in Question 4.
- 8 Write a structure declaration named Measurement, with the following members:
  - miles, an integer
  - meters, a long integer
- 9 Write a structure declaration named Destination, with the following members:
  - city, a string object
  - distance, a Measurement structure (declared in Question 8)
  - Also define a variable of this structure type.
- 10 Write statements that store the following data in the variable you defined in Question 9:
  - City: Tupelo
  - Miles: 375
  - Meters: 603,375

