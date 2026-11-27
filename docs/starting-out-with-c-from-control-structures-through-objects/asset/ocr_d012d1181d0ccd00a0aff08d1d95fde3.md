If the argument is already an uppercase letter, toupper returns it unchanged. The following statement causes the character z to be displayed:

```
cout << toupper('Z');
```

Any nonletter argument passed to toupper is returned as it is. Each of the following statements display toupper's argument without any change:

+   - `cout << toupper('*'); // Displays *`
+   - `cout << toupper('&'); // Displays &`
+   - `cout << toupper('8'); // Displays 8`

toupper and tolower don't actually cause the character argument to change, they simply return the upper- or lowercase equivalent of the argument. For example, in the following program segment, the variable letter is set to the value 'A'. The tolower function returns the character 'a', but letter still contains 'A'.

```
char letter = 'A';
cout << tolower(letter) << endl;
cout << letter << endl;
```

These statements will cause the following to be displayed:

a
A

Program 10-3 demonstrates the toupper function in an input validation loop.

# Program 10-3

```
1 // This program calculates the area of a circle. It asks the user
2 // if he or she wishes to continue. A loop that demonstrates the
3 // 'toupper' function repeats until the user enters 'y', 'Y',
4 // 'n', or 'N'.
5 #include <iostream>
6 #include <cctype>
7 #include <iomanip>
8 using namespace std;
9
10 int main()
11 {
12 const double PI = 3.14159; // Constant for pi
13 double radius; // The circle's radius
14 char goAgain; // To Hold Y or N
15
16 cout << "This program calculates the area of a circle.\n";
17 cout << fixed << setprecision(2);
18
19 do
20 {
21 // Get the radius and display the area.
22 cout << "Enter the circle's radius: ";
23 cin >> radius;
24 cout << "The area is " << (PI * radius * radius);
25 cout << endl;
```