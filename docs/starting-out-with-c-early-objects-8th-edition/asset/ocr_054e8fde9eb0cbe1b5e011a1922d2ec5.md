# # Using switch in Menu-Driven Systems

The switch statement is a natural mechanism for building menu-driven systems like the one we built in Program 4-10. However in that program, once the user selects which health club package to purchase, the program uses an if/else if statement to calculate the charges. Program 4-27 is a modification of that program that uses a switch statement instead. Notice how the switch statement is nested inside an if statement that validates the user's menu choice before prompting for the number of months. This means that the prompt and input for the number of months only has to appear once. It also means that the user is never prompted to enter the number of months if the menu choice is invalid.

```
Program 4-27

1 // This menu-driven program uses a switch statement to carry out
2 // the appropriate set of actions based on the user's menu choice.
3 #include <iostream>
4 #include <iomanip>
5 using namespace std;
6
7 int main()
8 {
9   // Constants for membership rates
10 const double ADULT_RATE = 120.0;
11 const double CHILD_RATE = 60.0;
12 const double SENIOR_RATE = 100.0;
13
14 int choice;       // Menu choice
15 int months;       // Number of months
16 double charges;   // Monthly charges
17
18 // Display the menu and get the user's choice
19 cout << "   Health Club Membership Menu\n\n";
20 cout << "1. Standard Adult Membership\n";
21 cout << "2. Child Membership\n";
22 cout << "3. Senior Citizen Membership\n";
23 cout << "4. Quit the Program\n\n";
24 cout << "Enter your choice: ";
25 cin >> choice;
26
27 // Validate and process the menu choice
28 if (choice >= 1 && choice <= 3)
29 {
30   cout << "For how many months? ";
31   cin >> months;
32
33   // Set charges based on user input
34   switch (choice)
35   {
36     case 1: charges = months * ADULT_RATE;
37             break;
38     case 2: charges = months * CHILD_RATE;
39             break;
40     case 3: charges = months * SENIOR_RATE;
41   }
42 }
```