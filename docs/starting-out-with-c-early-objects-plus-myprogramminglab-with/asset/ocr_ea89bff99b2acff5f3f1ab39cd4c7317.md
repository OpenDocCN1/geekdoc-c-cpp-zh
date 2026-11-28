A more practical use of a static member variable is demonstrated in Program 11-2. The Budget class is used to gather the budget requests for all the divisions of a company. The class uses a static member, corpBudget, to hold the amount of the overall corporate budget. When the member function addBudget is called, its argument is added to the current contents of corpBudget. By the time the program is finished, corpBudget will contain the total of all the values placed there by all the Budget class objects.

# Program 11-2

```
Contents of budget.h
1 #ifndef BUDGET_H
2 #define BUDGET_H
3
4 class Budget
5 {
6 private:
7 static double corpBudget;
8 static double divBudget;
9 public:
10 Budget() { divBudget = 0; }
11 void addBudget(double b)
12 { divBudget += b; corpBudget += divBudget; }
13 double getDivBudget() const { return divBudget; }
14 double getCorpBudget() const { return corpBudget; }
15 };
16 #endif
```

```
Contents of main program, pr11-2.cpp
1 // This program demonstrates a static class member variable.
2 #include <iostream>
3 #include <iomanip>
4 #include "budget.h" // For Budget class declaration
5 using namespace std;
6
7 // Definition of the static member of the Budget class
8 double Budget::corpBudget = 0;
9
10 int main()
11 {
12 const int N_DIVISIONS = 4;
13 Budget divisions[N_DIVISIONS];
14
15 // Get the budget request for each division
16 for (int count = 0; count < N_DIVISIONS; count++)
17 {
18 double bud;
19
20 cout << "Enter the budget request for division ";
21 cout << (count + 1) << ": ";
22 cin >> bud;
23 divisions[count].addBudget(bud);
24 }
25
```