# Program 18-3 (continued)

```
50 /**********************************************************************
51 // The getStackSize function gets the desired *
52 // stack size, which is assigned to the *
53 // reference parameter. *
54 //**********************************************************************
55 void getStackSize(int &size)
56 {
57 // Get the desired stack size.
58 cout << "How big should I make the stack? ";
59 cin >> size;
60
61 // Validate the size.
62 while (size < 1)
63 {
64 cout << "Enter 1 or greater: ";
65 cin >> size;
66 }
67 }
68
69 /**********************************************************************
70 // The menu function displays the menu and gets *
71 // the user's choice, which is assigned to the *
72 // reference parameter. *
73 //**********************************************************************
74 void menu(int &choice)
75 {
76 // Display the menu and get the user's choice.
77 cout << "\nWhat do you want to do?\n"
78 << "PUSH_CHOICE"
79 << " - Push an item onto the stack\n"
80 << "POP_CHOICE"
81 << " - Pop an item off the stack\n"
82 << "QUIT_CHOICE"
83 << " - Quit the program\n\n"
84 << "Enter your choice: ";
85 cin >> choice;
86
87 // Validate the choice
88 while (choice < PUSH_CHOICE || choice > QUIT_CHOICE)
89 {
90 cout << "Enter a valid choice: ";
91 cin >> choice;
92 }
93 }
94
95 /**********************************************************************
96 // The pushItem function gets an item from the *
97 // user and pushes it onto the stack. *
98 //**********************************************************************
99 void pushItem(Stack<string> &stack)
100
```