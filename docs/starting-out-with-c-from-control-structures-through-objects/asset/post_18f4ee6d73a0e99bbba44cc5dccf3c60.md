
## Destructors and Dynamically Allocated Class Objects

If a class object has been dynamically allocated by the new operator, its memory should be released when the object is no longer needed. For example, in the following code objectPtr is a pointer to a dynamically allocated ContactInfo class object.

```
// Define a ContactInfo pointer.
ContactInfo *objectPtr;
```

```
// Dynamically create a ContactInfo object.
objectPtr = new ContactInfo("Kristen Lee", "555-2021");
```

The following statement shows the delete operator being used to destroy the dynamically created object.

```
delete objectPtr;
```

When the object pointed to by objectPtr is destroyed, its destructor is automatically called.

## Checkpoint

- 13.12 Briefly describe the purpose of a constructor:
- 13.13 Briefly describe the purpose of a destructor.
- 13.14 A member function that is never declared with a return data type, but that may have arguments is
  - A) The constructor
  - B) The destructor
  - C) Both the constructor and the destructor
  - D) Neither the constructor nor the destructor
- 13.15 A member function that is never declared with a return data type and can never have arguments is
  - A) The constructor
  - B) The destructor
  - C) Both the constructor and the destructor
  - D) Neither the constructor nor the destructor
- 13.16 Destructor function names always start with
  - A) A number
  - B) Tilde character (~)
  - C) A data type name
  - D) None of the above
- 13.17 A constructor that requires no arguments is called
  - A) A default constructor
  - B) An overloaded constructor
  - C) A null constructor
  - D) None of the above

13.18 TRUE or FALSE: Constructors are never declared with a return data type.

13.19 TRUE or FALSE: Destructors are never declared with a return type.

13.20 TRUE or FALSE: Destructors may take any number of arguments.

## 13.10 Overloading Constructors

### CONCEPT: A class can have more than one constructor.

Recall from Chapter 6 that when two or more functions share the same name, the function is said to be overloaded. Multiple functions with the same name may exist in a C++ program, as long as their parameter lists are different.

A class's member functions may be overloaded, including the constructor. One constructor might take an integer argument, for example, while another constructor takes a double. There could even be a third constructor taking two integers. As long as each constructor takes a different list of parameters, the compiler can tell them apart. For example, the string class has several overloaded constructors. The following statement creates a string object with no arguments passed to the constructor:

```
string str;
```

This executes the string class's default constructor, which stores an empty string in the object. Another way to create a string object is to pass a string literal as an argument to the constructor, as shown here:

```
string str("Hello");
```

This executes an overloaded constructor, which stores the string "Hello" in the object.

Let's look at an example of how you can create overloaded constructors. The InventoryItem class holds the following data about an item that is stored in inventory:

- Item's description (a string object)
- Item's cost (a double)
- Number of units in inventory (an int)

The following code shows the class. To simplify the code, all the member functions are written inline. (This file is stored in the Student Source Code Folder Chapter 13\InventoryItem)

### Contents of InventoryItem.h

```
1 // This class has overloaded constructors.
2
3 #ifndef INVENTORYITEM_H
4 #define INVENTORYITEM_H
5 #include <string>
6 using namespace std;
7
8 class InventoryItem
{
private:
string description; // The item description
double cost; // The item cost
int units; // Number of units on hand
public:
// Constructor #1
InventoryItem()
{ // Initialize description, cost, and units.
description = "";
cost = 0.0;
units = 0; }
// Constructor #2
InventoryItem(string desc)
{ // Assign the value to description.
description = desc;
// Initialize cost and units.
cost = 0.0;
units = 0; }
// Constructor #3
InventoryItem(string desc, double c, int u)
{ // Assign values to description, cost, and units.
description = desc;
cost = c;
units = u; }
// Mutator functions
void setDescription(string d)
{ description = d; }
void setCost(double c)
{ cost = c; }
void setUnits(int u)
{ units = u; }
// Accessor functions
string getDescription() const
{ return description; }
double getCost() const
{ return cost; }
int getUnits() const
{ return units; }
};
#endif
```

The first constructor appears in lines 15 through 19. It takes no arguments, so it is the default constructor. It initializes the description variable to an empty string. The cost and units variables are initialized to 0.

The second constructor appears in lines 22 through 28. This constructor accepts only one argument, the item description. The cost and units variables are initialized to 0.

The third constructor appears in lines 31 through 35. This constructor accepts arguments for the description, cost, and units.

The mutator functions set values for description, cost, and units. Program 13-12 demonstrates the class. (This file is also stored in the Student Source Code Folder Chapter 13\InventoryItem.)

### Program 13-12

```
// This program demonstrates a class with overloaded constructors.
#include <iostream>
#include <iomanip>
#include "InventoryItem.h"
using namespace std;

int main()
{
   // Create an InventoryItem object and call
   // the default constructor.
   InventoryItem item1;       // Set the description
   item1.setDescription("Hammer"); // Set the cost
   item1.setCost(6.95);       // Set the units
   item1.setUnits(12);

   // Create an InventoryItem object and call
   // constructor #2.
   InventoryItem item2("Pliers");

   // Create an InventoryItem object and call
   // constructor #3.
   InventoryItem item3("Wrench", 8.75, 20);

   cout << "The following items are in inventory:\n";
   cout << setprecision(2) << fixed << showpoint;

   // Display the data for item 1.
   cout << "Description: " << item1.getDescription() << endl;
   cout << "Cost: $" << item1.getCost() << endl;
   cout << "Units on Hand: " << item1.getUnits() << endl << endl;

   // Display the data for item 2.
   cout << "Description: " << item2.getDescription() << endl;
   cout << "Cost: $" << item2.getCost() << endl;
   cout << "Units on Hand: " << item2.getUnits() << endl << endl;

   // Display the data for item 3.
   cout << "Description: " << item3.getDescription() << endl;
   cout << "Cost: $" << item3.getCost() << endl;
   cout << "Units on Hand: " << item3.getUnits() << endl;
   return 0;
}
```

### Program Output

The following items are in inventory:
Description: Hammer
Cost: $6.95
Units on Hand: 12

Description: Pliers
Cost: $0.00
Units on Hand: 0

Description: Wrench
Cost: $8.75
Units on Hand: 20

## Only One Default Constructor and One Destructor

When an object is defined without an argument list for its constructor, the compiler automatically calls the default constructor. For this reason, a class may have only one default constructor. If there were more than one constructor that could be called without an argument, the compiler would not know which one to call by default.

Remember, a constructor whose parameters all have a default argument is considered a default constructor. It would be an error to create a constructor that accepts no parameters along with another constructor that has default arguments for all its parameters. In such a case the compiler would not be able to resolve which constructor to execute.

Classes may also only have one destructor. Because destructors take no arguments, the compiler has no way to distinguish different destructors.

## Other Overloaded Member Functions

Member functions other than constructors can also be overloaded. This can be useful because sometimes you need several different ways to perform the same operation. For example, in the InventoryItem class we could have overloaded the setCost function as shown here:

```
void setCost(double c)
{
 cost = c;
}

void setCost(string c)
{
 cost = atof(c.c_str());
}
```

The first version of the function accepts a double argument and assigns it to cost. The second version of the function accepts a string object. This could be used where you have the cost of the item stored in a string object. The function calls the atof function to convert the string to a double, and assigns its value to cost.
