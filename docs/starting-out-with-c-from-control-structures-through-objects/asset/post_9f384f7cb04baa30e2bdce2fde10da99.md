
14	void addBudget(double b)
15	{
16		divisionBudget += b;
17		corpBudget += b;
18	}
19	double getDivisionBudget() const
20	{
21		return divisionBudget;
22	}
23	double getCorpBudget() const
24	{
25		return corpBudget;
26	}
27	// Definition of static member variable corpBudget
28	double Budget::corpBudget = 0;
29	#endif

### Program 14-2

```
1	// This program demonstrates a static class member variable.
2
3	#include <iostream>
4	#include <iomanip>
5	#include "Budget.h"
6	using namespace std;
7
8	int main()
9	{
10		int count; // Loop counter
11		const int NUM_DIVISIONS = 4; // Number of divisions
12		Budget divisions[NUM_DIVISIONS]; // Array of Budget objects
13
14		// Get the budget requests for each division.
15		for (count = 0; count < NUM_DIVISIONS; count++)
16		{
17			double budgetAmount;
18			cout << "Enter the budget request for division ";
19			cout << (count + 1) << ": ";
20			cin >> budgetAmount;
21			divisions[count].addBudget(budgetAmount);
22		}
23
24		// Display the budget requests and the corporate budget.
25		cout << fixed << showpoint << setprecision(2);
26		cout << "\nHere are the division budget requests:\n";
27		for (count = 0; count < NUM_DIVISIONS; count++)
28		{
29			cout << "\tDivision " << (count + 1) << "\t$ ";
30			cout << divisions[count].getDivisionBudget() << endl;
31		}
32		cout << "\tTotal Budget Requests:\t$ ";
33		cout << divisions[0].getCorpBudget() << endl;
34		return 0;
35	}
```

### Program 14-2 (continued)

**Program Output with Example Input Shown in Bold**

Enter the budget request for division 1: **100000** [Enter]
Enter the budget request for division 2: **200000** [Enter]
Enter the budget request for division 3: **300000** [Enter]
Enter the budget request for division 4: **400000** [Enter]

Here are the division budget requests:
Division 1 $ 100000.00
Division 2 $ 200000.00
Division 3 $ 300000.00
Division 4 $ 400000.00
Total Budget Requests: $ 1000000.00

### Static Member Functions

You declare a static member function by placing the static keyword in the function's prototype. Here is the general form:

```
static ReturnType FunctionName (ParameterTypeList);
```

A function that is a static member of a class cannot access any nonstatic member data in its class. With this limitation in mind, you might wonder what purpose static member functions serve. The following two points are important for understanding their usefulness:

- Even though static member variables are declared in a class, they are actually defined outside the class declaration. The lifetime of a class's static member variable is the lifetime of the program. This means that a class's static member variables come into existence before any instances of the class are created.
- A class's static member functions can be called before any instances of the class are created. This means that a class's static member functions can access the class's static member variables before any instances of the class are defined in memory. This gives you the ability to create very specialized setup routines for class objects.

Program 14-3, a modification of Program 14-2, demonstrates this feature. It asks the user to enter the main office's budget request before any division requests are entered. The Budget class has been modified to include a static member function named mainOffice. This function adds its argument to the static corpBudget variable, and is called before any instances of the Budget class are defined. (These files are stored in the Student Source Code Folder Chapter 14\Budget Version 2.)

### Contents of Budget.h (Version 2)

```
1 #ifndef BUDGET_H
2 #define BUDGET_H
3
4 // Budget class declaration
5 class Budget
6 {
7   private:
8     static double corpBudget; // Static member variable
9     double divisionBudget; // Instance member variable
10
11   public:
12     Budget()
13     { divisionBudget = 0; }
14     void addBudget(double b)
15     { divisionBudget += b;
16       corpBudget += b; }
17     double getDivisionBudget() const
18     { return divisionBudget; }
19     double getCorpBudget() const
20     { return corpBudget; }
21     static void mainOffice(double); // Static member function
22 };
23 #endif
```

### Contents of Budget.cpp

```
#include "Budget.h"
// Definition of corpBudget static member variable
double Budget::corpBudget = 0;
// Definition of static member function mainOffice.
void Budget::mainOffice(double moffice)
{
   corpBudget += moffice;
}
```

### Program 14-3

```
// This program demonstrates a static member function.
#include <iostream>
#include <iomanip>
#include "Budget.h"
using namespace std;
int main()
{
   int count;
   double mainOfficeRequest; // Main office budget request
   const int NUM_DIVISIONS = 4; // Number of divisions
   (program continues)
```

### Program 14-3 (continued)

```
// Get the main office's budget request.
// Note that no instances of the Budget class have been defined.
cout << "Enter the main office's budget request: ";
cin >> mainOfficeRequest;
Budget::mainOffice(mainOfficeRequest);

Budget divisions[NUM_DIVISIONS]; // An array of Budget objects.

// Get the budget requests for each division.
// (for count = 0; count < NUM_DIVISIONS; count++)
{
    double budgetAmount;
    cout << "Enter the budget request for division ";
    cout << (count + 1) << ": ";
    cin >> budgetAmount;
    divisions[count].addBudget(budgetAmount);
}

// Display the budget requests and the corporate budget.
cout << fixed << showpoint << setprecision(2);
cout << "\nHere are the division budget requests:\n";
for (count = 0; count < NUM_DIVISIONS; count++)
{
    cout << "\nDivision " << (count + 1) << "\t$";
    cout << divisions[count].getDivisionBudget() << endl;
}
cout << "\n\tTotal Budget Requests:\t$ ";
cout << divisions[0].getCorpBudget() << endl;

return 0;
}
```

### Program Output with Example Input Shown in Bold

Enter the main office's budget request: 100000 [Enter]
Enter the budget request for division 1: 100000 [Enter]
Enter the budget request for division 2: 200000 [Enter]
Enter the budget request for division 3: 300000 [Enter]
Enter the budget request for division 4: 400000 [Enter]

Here are the division budget requests:
Division 1 $ 100000.00
Division 2 $ 200000.00
Division 3 $ 300000.00
Division 4 $ 400000.00
Total Requests (including main office): $ 1100000.00

Notice in line 17 the statement that calls the static function mainOffice:

```
Budget::mainOffice(amount);
```

Calls to static member functions do not use the regular notation of connecting the function name to an object name with the dot operator. Instead, static member functions are called by connecting the function name to the class name with the scope resolution operator.

NOTE: If an instance of a class with a static member function exists, the static member function can be called with the class object name and the dot operator, just like any other member function.

## 14.2 Friends of Classes

CONCEPT: A friend is a function or class that is not a member of a class, but has access to the private members of the class.

Private members are hidden from all parts of the program outside the class, and accessing them requires a call to a public member function. Sometimes you will want to create an exception to that rule. A friend function is a function that is not part of a class, but that has access to the class's private members. In other words, a friend function is treated as if it were a member of the class. A friend function can be a regular stand-alone function, or it can be a member of another class. (In fact, an entire class can be declared a friend of another class.)

In order for a function or class to become a friend of another class, it must be declared as such by the class granting it access. Classes keep a “list” of their friends, and only the external functions or classes whose names appear in the list are granted access. A function is declared a friend by placing the key word friend in front of a prototype of the function. Here is the general format:

```
friend ReturnType FunctionName ( ParameterTypeList )
```

In the following declaration of the Budget class, the addBudget function of another class, AuxiliaryOffice has been declared a friend. (This file is stored in the Student Source Code Folder Chapter 14\Budget Version 3.)

### Contents of Budget.h (Version 3)

```
1 #ifndef BUDGET_H
2 #define BUDGET_H
3
4 #include "Auxil.h"
5
6 // Budget class declaration
7 class Budget
8 {
9 private:
10 static double corpBudget; // Static member variable
11 double divisionBudget; // Instance member variable
12 public:
13 Budget()
14 { divisionBudget = 0; }
15
16 void addBudget(double b)
17 { divisionBudget += b;
18 corpBudget += b; }
```
