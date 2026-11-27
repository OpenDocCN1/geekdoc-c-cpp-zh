```
public:
   Budget()
   { divisionBudget = 0; }
   void addBudget(double b)
   { divisionBudget += b;
     corpBudget += b; }
   double getDivisionBudget() const
   { return divisionBudget; }
   double getCorpBudget() const
   { return corpBudget; }
   static void mainOffice(double); // Static member function
};
#endif
```

# Contents of Budget.cpp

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

# Program 14-3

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