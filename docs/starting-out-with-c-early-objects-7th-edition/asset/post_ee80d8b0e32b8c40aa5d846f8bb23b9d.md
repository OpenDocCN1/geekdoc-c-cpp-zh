
## Contents of budget.cpp

```cpp
#include "budget.h"
#include <iomanip>
using namespace std;

// Definition of static member.
double Budget::corpbudg = 0;

///////////////////////////////////////////////////////////////
// Definition of static member function mainOffice *
// This function adds the main office's budget request to *
// the corpbudg variable. *
///////////////////////////////////////////////////////////////
void Budget::mainOffice(double budReq)
{
    corpbudg += budReq;
}
```

## Contents of main.cpp

```cpp
#include "budget.h"
#include "depart.h"
#include <iomanip>
using namespace std;

// Function prototype.
void addBudget(double, Department &);

///////////////////////////////////////////////////////////////
// Definition of member function addBudget *
// The addBudget function is a friend of the Budget class. *
// It adds the value of argument b to the static *
// corpbudg member variable of the Budget class. *
///////////////////////////////////////////////////////////////
void Budget::addBudget(double b)
{
    corpbudg += b;
}
```

## Contents of main program prog1-4.cpp

```cpp
// This program demonstrates a static class member variable.
#include <iostream>
#include "budget.h"
#include "depart.h"
using namespace std;

int main()
{
   const int M_DIVISIONS = 4;
   // Get the budget requests for the divisions and
   // their auxiliary offices as prompted.
   double amounts;
   // Budget.mainOfficeAmount);
   // Budget.mainOfficeAmount);
   // Create the division and auxiliary offices.
   Budget divisions[M_DIVISIONS];
   Aux offices[AUX_DIVISIONS];
   cout << "Enter the budget requests for the divisions and ";
   cout << "auxiliary offices as appropriate:";
   for (int count = 0; count < M_DIVISIONS; count++)
   {
      double bud;
      cout << "Division " << (count + 1) << ": ";
      cin >> bud;
      divisions[count].addBudget(bud);
      mainOffice.addBudget(divisions[count].
                           getDivisionBudget());
   }
   cout << "Here are the division budget requests:";
   for (int count = 0; count < M_DIVISIONS; count++)
   {
      cout << "Division " << (count + 1) << ": $ ";
      cout << divisions[count].getDivisionBudget() << endl;
      cout << "Auxiliary Office of Division " << (count + 1) << ": $ ";
      cout << offices[count].getDivisionBudget() << endl;
   }
   // Print total requests.
   cout << "Total requests (including main office): $ ";
   cout << Budget::getCorpBudget() << endl;
   return 0;
}
```

Program Output with Example Input Shown in Bold

Enter the main office's budget request: 100000[Enter]
Enter the budget requests for the divisions and
their auxiliary offices as prompted:
Division 1: 100000[Enter]
Auxiliary Office of Division 1: 50000[Enter]
Division 2: 200000[Enter]
Auxiliary Office of Division 2: 40000[Enter]
Division 3: 300000[Enter]
Auxiliary Office of Division 3: 70000[Enter]
Division 4: 400000[Enter]
Auxiliary Office of Division 4: 50000[Enter]
Division 5: 500000[Enter]
Auxiliary Office of Division 5: 60000[Enter]
Here are the division budget requests:
Division: Office of Division 1 $ 100000.00
Auxiliary: Division 1 $ 50000.00
Division: Office of Division 2 $ 200000.00
Auxiliary: Division 2 $ 40000.00
Division: Office of Division 3 $ 300000.00
Auxiliary: Division 3 $ 70000.00
Division: Office of Division 4 $ 400000.00
Auxiliary: Division 4 $ 50000.00
Division: Office of Division 5 $ 500000.00
Auxiliary: Division 5 $ 60000.00
Total Requests (including main office): $ 1232500.00

NOTE: As mentioned before, it is possible to make an entire class a friend of another class. The subject class could make the Aux class its friend with the following declaration:

```cpp
class Aux;
```

This may not be a good idea, however. Every member function of Aux (including ones that may be added later) would have access to the private members of the class. The best practice is to declare as friends only those functions that must have access to the private members of the class.

## Checkpoint

- 11.1 What is the difference between an instance member variable and a static member variable?

- 11.2 Static member variables are declared inside the class declaration. Where are static member variables defined?

- 11.3 Does a static member variable come into existence in memory before, at the same time as, or after any instances of its class?

- 11.4 What limitation does a static member function have?

- 11.5 What action is possible with a static member function that isn't possible with an instance member function?

- 11.6 If class x declares function z as a friend, does function z become a member of class x?

- 11.7 Suppose that class Y is a friend of class X, meaning that the member functions of class Y have access to all the members of class x. Should the friend key word appear in class Y's declaration or in class X's declaration?

## 11.4 Memberwise Assignment

CONCEPT: The = operator may be used to assign one object to another, or to initialize one object with another object's data. By default, each member of one object is copied to its counterpart in the other object. Like other variables (except arrays), objects may be assigned to each other using the = operator. As an example, consider Program 11-5, which uses a Rectangle class similar to the one discussed in Chapter7:

### Program 11-5

```cpp
// 11.5 This program demonstrates object assignment.
#include <iostream>
#include <iomanip>
using namespace std;

class Rectangle
{
private:
    double width, length;

public:
    Rectangle(double width, double length)
    {
        this->width = width;
        this->length = length;
    }

    double getWidth() { return width; }
    double getLength() { return length; }
    double getArea()
    {
        return width * length;
    }

    void output()
    {
        cout << "Width: " << width << endl;
        cout << "Length: " << length << endl;
        cout << "Area: " << getArea() << endl;
    }
};

int main()
{
   // Set up rectangle objects.
   Rectangle box1(10, 20), box2(10, 10);

   // Display the rectangle objects.
   cout << "Box 1 data:\n";
   cout << "Width: " << box1.getWidth()
        << ", Length: " << box1.getLength() << endl;
   cout << "Box 2 data:\n";
   cout << "Width: " << box2.getWidth()
        << ", Length: " << box2.getLength() << endl;

   // Assignment.
   box2 = box1;

   // Display the rectangle objects.
   cout << "Box 1 data:\n";
   cout << "Width: " << box1.getWidth()
        << ", Length: " << box1.getLength() << endl;
   cout << "Box 2 data:\n";
   cout << "Width: " << box2.getWidth()
        << ", Length: " << box2.getLength() << endl;

   return 0;
}
```

> Program Output
> Before the assignment
> Box 1 data: Width is 10, Length is 20
> Box 2 data: Width is 10, Length is 10
> After the assignment
> Box 1 data: Width is 10, Length is 20
> Box 2 data: Width is 10, Length is 20

As you can see, the statement box2 = box1; copied the width and length variables of box1 directly into the width and length variables of box2.

Memberwise assignment also occurs when one object is assigned to another object’s values. Remember the difference between assignment and initialization: assignment between two objects that already exist, and initialization happens to an object being created. Consider the following program segment:

```cpp
Rectangle box2(10, 20);
```

The second statement defines a Rectangle object box2 and initializes it to the values stored in box1.
