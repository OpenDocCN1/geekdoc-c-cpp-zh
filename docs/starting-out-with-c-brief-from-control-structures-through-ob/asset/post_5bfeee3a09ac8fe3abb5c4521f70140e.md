
> NOTE: If an instance of a class with a static member function exists, the static member function can be called with the class object name and the dot operator, just like any other member function.

## Friends of Classes

CONCEPT: A friend is a function or class that is not a member of a class, but has access to the private members of the class.

Private members are hidden from all parts of the program outside the class, and accessing them requires a call to a public member function. Sometimes you will want to create an exception to that rule. A friend function is a function that is not part of a class, but that has access to the class's private members. In other words, a friend function is treated as if it were a member of the class. A friend function can be a regular stand-alone function, or it can be a member of another class. (In fact, an entire class can be declared a friend of another class.)

In order for a function or class to become a friend of another class, it must be declared as such by the class granting it access. Classes keep a “list” of their friends, and only the external functions or classes whose names appear in the list are granted access. A function is declared a friend by placing the key word friend in front of a prototype of the function. Here is the general format:

```
friend ReturnType FunctionName (ParameterTypeList)
```

In the following declaration of the Budget class, the addBudget function of another class, AuxiliaryOffice has been declared a friend. (This file is stored in the Student Source Code Folder Chapter 14\Budget Version 3.)

### Contents of Budget.h (Version 3)

```
1 #ifndef BUDGET_H
2 #define BUDGET_H
3 #include "Auxil.h"
4
5 // Budget class declaration
6 class Budget
7 {
8 private:
9 static double corpBudget; // Static member variable
10 double divisionBudget; // Instance member variable
11 public:
12 Budget()
13 { divisionBudget = 0; }
14
15 void addBudget(double b)
16 { divisionBudget += b;
17 corpBudget += b; }
double getDivisionBudget() const
{ return divisionBudget; }

double getCorpBudget() const
{ return corpBudget; }

// Static member function
static void mainOffice(double);

// Friend function
friend void AuxiliaryOffice::addBudget(double, Budget &);
};
#endif
```

Let's assume another class, AuxiliaryOffice, represents a division's auxiliary office, perhaps in another country. The auxiliary office makes a separate budget request, which must be added to the overall corporate budget. The friend declaration of the AuxiliaryOffice::addBudget function tells the compiler that the function is to be granted access to Budget's private members. Notice the function takes two arguments: a double and a reference object of the Budget class. The Budget class object that is to be modified by the function is passed to it, by reference, as an argument. The following code shows the declaration of the AuxiliaryOffice class. (This file is stored in the Student Source Code Folder Chapter 14\Budget Version 3.)

### Contents of Auxil.h

```
#ifndef AUXIL_H
#define AUXIL_H

class Budget; // Forward declaration of Budget class

// Aux class declaration
class AuxiliaryOffice
{
private:
    double auxBudget;
public:
    AuxiliaryOffice()
    { auxBudget = 0; }

    double getDivisionBudget() const
    { return auxBudget; }

    void addBudget(double, Budget &);
};
#endif
```

### Contents of Auxil.cpp

```
1 #include "Auxil.h"
2 #include "Budget.h"
3
4 //***************************************************************
5 // Definition of member function mainOffice. *
6 // This function is declared a friend by the Budget class. *
7 // It adds the value of argument b to the static corpBudget. *
8 // member variable of the Budget class. *
9 //***************************************************************
10
11 void AuxiliaryOffice::addBudget(double b, Budget &div)
12 {
13    auxBudget += b;
14   div.corpBudget += b;
15 }
```

Notice the Auxil.h file contains the following statement in line 4:

```
class Budget; // Forward declaration of Budget class
```

This is a forward declaration of the Budget class. It simply tells the compiler that a class named Budget will be declared later in the program. This is necessary because the compiler will process the Auxil.h file before it processes the Budget class declaration. When it is processing the Auxil.h file it will see the following function declaration in line 9:

```
void addBudget(double, Budget &);
```

The addBudget function's second parameter is a Budget reference variable. At this point, the compiler has not processed the Budget class declaration, so, without the forward declaration, it wouldn't know what a Budget reference variable is.

The following code shows the definition of the addBudget function. (This file is also stored in the Student Source Code Folder Chapter 14\Budget Version 3.)

### Contents of Auxil.cpp

```
1 #include "Auxil.h"
2 #include "Budget.h"
3
4 //***************************************************************
5 // Definition of member function mainOffice. *
6 // This function is declared a friend by the Budget class. *
7 // It adds the value of argument b to the static corpBudget. *
8 // member variable of the Budget class. *
9 //***************************************************************
10
11 void AuxiliaryOffice::addBudget(double b, Budget &div)
12 {
13    auxBudget += b;
14   div.corpBudget += b;
15 }
```

The parameter div, a reference to a Budget class object, is used in line 14. This statement adds the parameter b to div.corpBudget. Program 14-4 demonstrates the classes.

### Program 14-4

```
// This program demonstrates a static member function.
#include <iostream>
#include <iomanip>
#include "Budget.h"
using namespace std;

int main()
{
   int count; // Loop counter
   double mainOfficeRequest; // Main office budget request
   const int NUM_DIVISIONS = 4; // Number of divisions

   // Get the main office's budget request.
   cout << "Enter the main office's budget request: ";
   cin >> mainOfficeRequest;
   Budget::mainOffice(mainOfficeRequest);

   Budget divisions[NUM_DIVISIONS]; // Array of Budget objects
   AuxiliaryOffice auxOffices[4]; // Array of AuxiliaryOffice

   // Get the budget requests for each division
   // and their auxiliary offices.
   for (count = 0; count < NUM_DIVISIONS; count++)
   {
      double budgetAmount; // To hold input

      // Get the request for the division office.
      cout << "Enter the budget request for division ";
      cout << (count + 1) << ": ";
      cin >> budgetAmount;
      divisions[count].addBudget(budgetAmount);

      // Get the request for the auxiliary office.
      cout << "Enter the budget request for that division's\n";
      cout << "auxiliary office: ";
      cin >> budgetAmount;
      auxOffices[count].addBudget(budgetAmount, divisions[count]);
   }

   // Display the budget requests and the corporate budget.
   cout << fixed << showpoint << setprecision(2);
   cout << "\nHere are the division budget requests:\n";
   for (count = 0; count < NUM_DIVISIONS; count++)
   {
      cout << "\tDivision " << (count + 1) << " \t$";
      cout << divisions[count].getDivisionBudget() << endl;
      cout << "\tAuxiliary office:\t$";
      cout << auxOffices[count].getDivisionBudget() << endl << endl;
   }

   cout << "Total Budget Requests:\t$ ";
   cout << divisions[0].getCorpBudget() << endl;
   return 0;
}
```

```
Program Output with Example Input Shown in Bold
Enter the main office's budget request: 10000 [Enter]
Enter the budget request for division 1: 10000 [Enter]
Enter the budget request for that division's auxiliary office: 50000 [Enter]
Enter the budget request for division 2: 200000 [Enter]
Enter the budget request for that division's auxiliary office: 40000 [Enter]
Enter the budget request for division 3: 30000 [Enter]
Enter the budget request for that division's auxiliary office: 70000 [Enter]
Enter the budget request for division 4: 400000 [Enter]
Enter the budget request for that division's auxiliary office: 65000 [Enter]

Here are the division budget requests:
Division 1: $100000.00
Auxiliary office: $50000.00

Division 2: $200000.00
Auxiliary office: $40000.00

Division 3: $300000.00
Auxiliary office: $70000.00

Division 4: $400000.00
Auxiliary office: $65000.00

Total Budget Requests: $ 1325000.00
```

As mentioned before, it is possible to make an entire class a friend of another class. The Budget class could make the AuxiliaryOffice class its friend with the following declaration:

```
friend class AuxiliaryOffice;
```

This may not be a good idea, however. Every member function of AuxiliaryOffice (including ones that may be added later) would have access to the private members of Budget. The best practice is to declare as friends only those functions that must have access to the private members of the class.

## Checkpoint

- 14.1 What is the difference between an instance member variable and a static member variable?
- 14.2 Static member variables are declared inside the class declaration. Where are static member variables defined?
- 14.3 Does a static member variable come into existence in memory before, at the same time as, or after any instances of its class?
- 14.4 What limitation does a static member function have?
