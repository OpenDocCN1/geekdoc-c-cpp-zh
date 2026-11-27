# Program 6-14

```
1 // This program converts cups to fluid ounces.
2 #include <iostream>
3 #include <iomanip>
4 using namespace std;
5
6 // Function prototypes
7 void showIntro();
8 double getCups();
9 double cupsToOunces(double);
10
11 int main()
12 {
13 // Variables for the cups and ounces.
14 double cups, ounces;
15
16 // Set up numeric output formatting.
17 cout << fixed << showpoint << setprecision(1);
18
19 // Display an intro screen.
20 showIntro();
21
22 // Get the number of cups.
23 cups = getCups();
24
25 // Convert cups to fluid ounces.
26 ounces = cupsToOunces(cups);
27
28 // Display the number of ounces.
29 cout << cups << " cups equals "
30 << ounces << " ounces.\n";
31
32 return 0;
33 }
34
35 //**********************************************
36 // The showIntro function displays an *
37 // introductory screen. *
38 //**********************************************
39
40 void showIntro()
41 {
42 cout << "This program converts measurements\n"
43 << "in cups to fluid ounces. For your\n"
44 << "reference the formula is:\n"
45 << " 1 cup = 8 fluid ounces\n\n";
46 }
47
48 //**********************************************
49 // The getCups function prompts the user *
50 // to enter the number of cups and then *
51 // returns that value as a double. *
52 //**********************************************
53
```