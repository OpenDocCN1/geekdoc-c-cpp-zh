One of the purposes of an enumerated data type is that the symbolic names help to make a program self-documenting. However, because these names are not strings, they are for use inside the program only. Using the Roster data type in our example, the following two statements would output a 2, not the name Sharon.

```
Roster student1 = Sharon;
cout << student1;
```

Because the symbolic names of an enumerated data type are associated with integer values, they may be used in a switch statement, as shown in Program 4-28. This program also demonstrates that it is possible to use an enumerated data type without actually creating any variables of that type.

# Program 4-28

```
1 // This program demonstrates an enumerated data type.
2 #include <iostream>
3 using namespace std;
4 
5 // Declare the enumerated type
6 enum Roster { Tom = 1, Sharon, Bill, Teresa, John };
7 // Sharon – John will be assigned default values 2–5.
8 int main()
9 {
10 int who;
11 
12 cout << "This program will give you a student's birthday.\n";
13 cout << "Whose birthday do you want to know?\n";
14 cout << "1 = Tom\n";
15 cout << "2 = Sharon\n";
16 cout << "3 = Bill\n";
17 cout << "4 = Teresa\n";
18 cout << "5 = John\n";
19 cin >> who;
20 
21 switch (who)
22 {
23 case Tom : cout << "\nTom's birthday is January 3.\n";
24 break;
25 case Sharon: cout << "\nSharon's birthday is April 22.\n";
26 break;
27 case Bill : cout << "\nBill's birthday is December 19.\n";
28 break;
29 case Teresa: cout << "\nTeresa's birthday is February 2.\n";
30 break;
31 case John : cout << "\nJohn's birthday is June 17.\n";
32 break;
33 default : cout << "\nInvalid selection\n";
34 }
35 return 0;
36 }
```