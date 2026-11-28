# Program 6-14 (continued)

```
13 int main()
14 {
15     // Constants for monthly membership rates
16     const double ADULT_RATE = 120.0,
17                    CHILD_RATE = 60.0,
18                    SENIOR_RATE = 100.0;
19 
20     int choice,
21         months;        // Number of months being paid
22 
23     // Set numeric output formatting
24     cout << fixed << showpoint << setprecision(2);
25 
26     do
27     {   displayMenu();
28        choice = getChoice();   // Assign choice the value returned
29                         // by the getChoice function
30        if (choice != 4)     // If user does not want to quit, proceed
31        {
32           cout << "For how many months? ";
33           cin >> months;
34 
35           switch (choice)
36           {
37              case 1: showFees("Adult", ADULT_RATE, months);
38                         break;
39              case 2: showFees("Child", CHILD_RATE, months);
40                         break;
41              case 3: showFees("Senior", SENIOR_RATE, months);
42           }
43        } while (choice != 4);
44        return 0;
45     }
46 
47    /************************************************************
48    *  displayMenu                                              *
49    *  This function clears the screen and then                 *
50    *  displays the menu choices.                              *
51    ************************************************************/
52    void displayMenu()
53    {
54       system("cls");      // Clear the screen.
55       cout << "\n   Health Club Membership Menu\n\n";
56       cout << "1. Standard Adult Membership\n";
57       cout << "2. Child Membership\n";
58       cout << "3. Senior Citizen Membership\n";
59       cout << "4. Quit the Program\n\n";
60    }
```