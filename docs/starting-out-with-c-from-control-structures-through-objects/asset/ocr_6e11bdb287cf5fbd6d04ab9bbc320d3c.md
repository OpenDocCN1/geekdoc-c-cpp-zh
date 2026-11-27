# Program 14-4

```
1 // This program demonstrates a static member function.
2 #include <iostream>
3 #include <iomanip>
4 #include "Budget.h"
5 using namespace std;
6 
7 int main()
8 {
9     int count; // Loop counter
10    double mainOfficeRequest; // Main office budget request
11   const int NUM_DIVISIONS = 4; // Number of divisions
12 
13   // Get the main office's budget request.
14   cout << "Enter the main office's budget request: ";
15   cin >> mainOfficeRequest;
16   Budget::mainOffice(mainOfficeRequest);
17 
18   Budget divisions[NUM_DIVISIONS]; // Array of Budget objects
19   AuxiliaryOffice auxOffices[4]; // Array of AuxiliaryOffice
20 
21   // Get the budget requests for each division
22   // and their auxiliary offices.
23   for (count = 0; count < NUM_DIVISIONS; count++)
24   {
25     double budgetAmount; // To hold input
26 
27     // Get the request for the division office.
28     cout << "Enter the budget request for division ";
29     cout << (count + 1) << ": ";
30     cin >> budgetAmount;
31     divisions[count].addBudget(budgetAmount);
32 
33     // Get the request for the auxiliary office.
34     cout << "Enter the budget request for that division's\n";
35     cout << "auxiliary office: ";
36     cin >> budgetAmount;
37     auxOffices[count].addBudget(budgetAmount, divisions[count]);
38   }
39 
40   // Display the budget requests and the corporate budget.
41   cout << fixed << showpoint << setprecision(2);
42   cout << "\nHere are the division budget requests:\n";
43   for (count = 0; count < NUM_DIVISIONS; count++)
44   {
45     cout << "\tDivision " << (count + 1) << "\t$";
46     cout << divisions[count].getDivisionBudget() << endl;
47     cout << "\tAuxiliary office:\t$";
48     cout << auxOffices[count].getDivisionBudget() << endl << endl;
49   }
50   cout << "\tTotal Budget Requests:\t$ ";
51   cout << divisions[0].getCorpBudget() << endl;
52   return 0;
53 }
```