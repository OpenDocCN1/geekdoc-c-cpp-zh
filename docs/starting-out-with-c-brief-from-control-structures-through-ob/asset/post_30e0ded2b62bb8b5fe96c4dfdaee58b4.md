
### Contents of Sale.h (Version 1)

```
// Specification file for the Sale class.
#ifndef SALE_H
#define SALE_H

class Sale
{
   private:
      double itemCost;    // Cost of the item
      double taxRate;     // Sales tax rate

   public:
      Sale(double cost, double rate)
      {  itemCost = cost;
         taxRate = rate;  }

      double getItemCost() const
      {  return itemCost;  }

      double getTaxRate() const
      {  return taxRate;  }

      double getTax() const
      {  return (itemCost * taxRate);  }

      double getTotal() const
      {  return (itemCost + getTax());  }
};
#endif
```

The itemCost member variable, declared in line 8, holds the selling price of the item. The taxRate member variable, declared in line 9, holds the sales tax rate. The constructor appears in lines 11 through 13. Notice that the constructor is written inline. It accepts two arguments, the item cost and the sales tax rate. These arguments are used to initialize the itemCost and taxRate member variables. The getItemCost member function, in lines 15 through 16, returns the value in itemCost, and the getTaxRate member function, in lines 18 through 19, returns the value in taxRate. The getTax member function, in lines 21 through 22, calculates and returns the amount of sales tax for the purchase. The getTotal member function, in lines 24 through 25, calculates and returns the total of the sale. The total is the item cost plus the sales tax. Program 13-8 demonstrates the class. (This file is stored in the Student Source Code Folder Chapter 13\Sale Version 1.)

### Program 13-8

```
// This program demonstrates passing an argument to a constructor.
#include <iostream>
#include <iomanip>
#include "Sale.h"
using namespace std;

int main()
{
   const double TAX_RATE = 0.06; // 6 percent sales tax rate
   double cost; // To hold the item cost

   // Get the cost of the item.
   cout << "Enter the cost of the item: ";
   cin >> cost;

   // Create a Sale object for this transaction.
   Sale itemSale(cost, TAX_RATE);

   // Set numeric output formatting.
   cout << fixed << showpoint << setprecision(2);

   // Display the sales tax and total.
   cout << "The amount of sales tax is $"
      << itemSale.getTax() << endl;
   cout << "The total of the sale is $";
   cout << itemSale.getTotal() << endl;

   return 0;
}
```

### Program Output with Example Input Shown in Bold

Enter the cost of the item: **10.00 [Enter]**
The amount of sales tax is $0.60
The total of the sale is $10.60

In the example run of the program the user enters 10.00 as the cost of the item. This value is stored in the local variable cost. In line 17 the itemSale object is created. The values of the cost variable and the TAX_RATE constant are passed as arguments to the constructor. As a result, the object's cost member variable is initialized with the value 10.00 and the rate member variable is initialized with the value 0.06. This is illustrated in Figure 13-17.

### Figure 13-17

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_772_0.png)

## Using Default Arguments with Constructors

Like other functions, constructors may have default arguments. Recall from Chapter 6 that default arguments are passed to parameters automatically if no argument is provided in the function call. The default value is listed in the parameter list of the function's declaration or function header. The following code shows a modified version of the Sale class. This version's constructor uses a default argument for the tax rate. (This file is stored in the Student Source Code Folder Chapter 13\Sale Version 2.)

### Contents of Sale.h (Version 2)

```
1 // This version of the Sale class uses a default argument
2 // in the constructor.
3
4 #ifndef SALE_H
5 #define SALE_H
6
7 class Sale
8 {
9    private:
10      double itemCost;    // Cost of the item
11      double taxRate;     // Sales tax rate
12    public:
13      Sale(double cost, double rate = 0.05)
14      {  itemCost = cost;
15         taxRate = rate;  }
16      double getItemCost() const
17      { return itemCost; }
18
19      double getTaxRate() const
20      { return taxRate; }
21
22      double getTax() const
23      { return (itemCost * taxRate); }
24
25      double getTotal() const
26      { return (itemCost + getTax()); }
27 };
28 #endif
```

If an object of this Sale class is defined with only one argument (for the cost parameter) passed to the constructor, the default argument 0.05 will be provided for the rate parameter. This is demonstrated in Program 13-9. (This file is stored in the Student Source Code Folder Chapter 13\Sale Version 2.)

### Program 13-9

```
1 // This Program uses a constructor's default argument.
2 #include <iostream>
3 #include <iomanip>
4 #include "Sale.h"
5 using namespace std;
6
int main()
{
    double cost; // To hold the item cost
    // Get the cost of the item.
    cout << "Enter the cost of the item: ";
    cin >> cost;
    // Create a Sale object for this transaction.
    // Specify the item cost, but use the default
    // tax rate of 5 percent.
    Sale itemSale(cost);
    // Set numeric output formatting.
    cout << fixed << showpoint << setprecision(2);
    // Display the sales tax and total.
    cout << "The amount of sales tax is $"
         << itemSale.getTax() << endl;
    cout << "The total of the sale is $"
         << itemSale.getTotal() << endl;
    return 0;
}
```

### Program Output with Example Input Shown in Bold

Enter the cost of the item: 10.00 [Enter]
The amount of sales tax is $0.50
The total of the sale is $10.50

## More About the Default Constructor

It was mentioned earlier that when a constructor doesn't accept arguments, it is known as the default constructor. If a constructor has default arguments for all its parameters, it can be called with no explicit arguments. It then becomes the default constructor. For example, suppose the constructor for the Sale class had been written as the following:

```
Sale(double cost = 0.0, double rate = 0.05)
{
    itemCost = cost;
    taxRate = rate;
}
```

This constructor has default arguments for each of its parameters. As a result, the constructor can be called with no arguments, as shown here:

```
Sale itemSale;
```

This statement defines a Sale object. No arguments were passed to the constructor, so the default arguments for both parameters are used. Because this constructor can be called with no arguments, it is the default constructor.

## Classes with No Default Constructor

When all of a class's constructors require arguments, then the class does not have a default constructor. In such a case you must pass the required arguments to the constructor when creating an object. Otherwise, a compiler error will result.

## 13.9 Destructors

CONCEPT: A destructor is a member function that is automatically called when an object is destroyed.

Destructors are member functions with the same name as the class, preceded by a tilde character (~). For example, the destructor for the Rectangle class would be named ~Rectangle.

Destructors are automatically called when an object is destroyed. In the same way that constructors set things up when an object is created, destructors perform shutdown procedures when the object goes out of existence. For example, a common use of destructors is to free memory that was dynamically allocated by the class object.

Program 13-10 shows a simple class with a constructor and a destructor. It illustrates when, during the program's execution, each is called.

### Program 13-10

```
// This program demonstrates a destructor.
#include <iostream>
using namespace std;

class Demo
{
   public:
      Demo();       // Constructor
      ~Demo();      // Destructor
};

Demo::Demo()
{
   cout << "Welcome to the constructor!\n";
}

Demo::~Demo()
{
   cout << "The destructor is now running.\n";
}

//**************************************************************
// Function main. *
//**************************************************************
 
int main()
{
Demo demoObject; // Define a demo object;
 
cout << "This program demonstrates an object\n";
cout << "with a constructor and destructor.\n";
return 0;
}
```

### Program Output

Welcome to the constructor!
This program demonstrates an object
with a constructor and destructor.
The destructor is now running.

The following code shows a more practical example of a class with a destructor. The InventoryItem class holds the following data about an item that is stored in inventory:

- The item's description
- The item's cost
- The number of units in inventory

The constructor accepts arguments for all three items. The description is passed as a pointer to a C-string. Rather than storing the description in a char array with a fixed size, the constructor gets the length of the C-string and dynamically allocates just enough memory to hold it. The destructor frees the allocated memory when the object is destroyed. (This file is stored in the Student Source Code Folder Chapter 13\InventoryItem Version 1.)

### Contents of InventoryItem.h (Version 1)

```
1 // Specification file for the InventoryItem class.
2 #ifndef INVENTORYITEM_H
3 #define INVENTORYITEM_H
4 #include <cstring> // Needed for strlen and strcpy
5 
6 // InventoryItem class declaration.
7 class InventoryItem
8 {
9 private:
10 char *description; // The item description
11 double cost; // The item cost
12 int units; // Number of units on hand
```
