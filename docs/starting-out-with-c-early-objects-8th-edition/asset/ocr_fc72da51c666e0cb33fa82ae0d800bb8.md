# Program 11-4 (continued)

# Contents of budget3.cpp

```
```cpp
#include "budget3.h"

// Definition of static member.
double Budget::corpBudget = 0;

//********************************************************************
// Definition of static member function mainOffice
// This function adds the main office's budget request to
// the corpBudget variable.
//********************************************************************
void Budget::mainOffice(double budReq)
{
   corpBudget += budReq;
}
```
```

# Contents of auxil.cpp

```
```cpp
#include "auxil.h"
#include "budget3.h"

//********************************************************************
// Definition of member function addBudget
// This function is declared a friend by the Budget class
// It adds the value of argument b to the static corpBudget
// member variable of the Budget class.
//********************************************************************
void Aux::addBudget(double b)
{
   auxBudget += b;
   Budget::corpBudget += auxBudget;
}
```
```

# Contents of main program pr11-4.cpp

```
```cpp
// This program demonstrates a static class member variable.
#include <iostream>
#include <iomanip>
#include "budget3.h"
using namespace std;

int main()
{
   const int N_DIVISIONS = 4;

   // Get the budget requests for the divisions and
   // offices
   cout << "Enter the main office's budget request: ";
   double amount;
   cin >> amount;
   Budget::mainOffice(amount);
```
```