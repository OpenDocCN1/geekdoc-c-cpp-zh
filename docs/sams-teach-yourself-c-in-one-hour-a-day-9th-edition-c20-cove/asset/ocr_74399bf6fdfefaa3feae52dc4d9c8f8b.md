# Input

# Listing 7.6 Using Multiple Return Statements in One Function

```
0: #include <iostream>
1: using namespace std;
2: const double PI = 3.14159265;
3:
4: void QueryAndCalculate()
5: {
6:     cout << "Enter radius: ";
7:     double radius = 0;
8:     cin >> radius;
9:
10:    cout << "Area: " << PI * radius * radius << endl;
11:
12:    cout << "Do you wish to calculate circumference (y/n)? ";
13:    char calcCircum = 'n';
14:   cin >> calcCircum;
15:
16:   if (calcCircum == 'n')
17:       return;
18:
19:   cout << "Circumference: " << 2 * PI * radius << endl;
20:   return;
21: }
22:
23: int main()
24: {
25:     QueryAndCalculate ();
26:     return 0;
27: }
```

# Output

# First run:

Enter radius: 1
Area: 3.14159
Do you wish to calculate circumference (y/n)? y
Circumference: 6.28319

# Next run:

Enter radius: 1
Area: 3.14159