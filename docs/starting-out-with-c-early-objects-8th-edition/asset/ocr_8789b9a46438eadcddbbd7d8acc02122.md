Static member functions are normally used to work with static member variables of the class. In fact, member functions that do not access any nonstatic members of their class, such as getCorpBudget() in Program 11-2, should be made static.

Program 11-3, a modification of Program 11-2, demonstrates this. It asks the user to enter the main office's budget request before any division requests are entered. The Budget class has been modified to include a static member function named mainOffice. This function adds its argument to the static corpBudget variable and is called before any instance of the Budget class is defined. The getCorpBudget() function has also been made static.

# Program 11-3

```
Contents of budget2.h
1 #ifndef BUDGET_H
2 #define BUDGET_H
3
4 class Budget
5 {
6 private:
7 static double corpBudget;
8 double divBudget;
9 public:
10 Budget() { divBudget = 0; }
11 void addBudget(double b)
12 { divBudget += b; corpBudget += divBudget; }
13 double getDivBudget() const { return divBudget; }
14 static double getCorpBudget() { return corpBudget; }
15 static void mainOffice(double);
16 };
17 #endif
```

```
Contents of budget2.cpp
1 #include "budget2.h"
2
3 // Definition of the static member of Budget class.
4 double Budget::corpBudget = 0;
5
6 /**********************************************************************
7 // Definition of static member function mainOffice *
8 // This function adds the main office's budget request to *
9 // the corpBudget variable. *
10 **********************************************************************/
11 void Budget::mainOffice(double budReq)
12 {
13 corpBudget += budReq;
14 }
```

```
Contents of main program, pr11-3.cpp
1 // This program demonstrates a static class member function.
2 #include <iostream>
3 #include <iomanip>
4 #include "budget2.h" // For Budget class declaration
5 using namespace std;
6
```