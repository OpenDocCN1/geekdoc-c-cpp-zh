If the argument is already an uppercase letter, toupper returns it unchanged. The following statement causes the character z to be displayed:

```
cout << toupper('Z');
```

Any nontype argument passed to toupper is returned as it is. Each of the following statements display toupper's argument without any change:

```
cout << toupper('*'); // Displays *
cout << toupper('8'); // Displays &
cout << toupper('$'); // Displays %
```

toupper and tolower don't actually cause the character argument to change, they simply return the upper- or lowercase equivalent of the argument. For example, in the following program segment, the variable letter is set to the value 'A'. The tolower function returns the character 'a', but letter still contains 'A'.

```
char letter = 'A';
cout << tolower(letter) << endl;
cout << letter << endl;
```

These statements will cause the following to be displayed:

```
a
A
```

Program 3 demonstrates the toupper function in an input validation loop.

# Program 3

```
// This program calculates the area of a circle. It asks the user
// if he or she wishes to continue. A loop that demonstrates the
// toupper function repeats until the user enters 'y', 'Y',
// 'n', or 'N'.
#include <iostream>
#include <cctype>
#include <iomanip>
using namespace std;
int main()
{
   const double PI = 3.14159; // Constant for pi
   double radius; // The circle's radius
   char goAgain; // To hold Y or N
   cout << "This program calculates the area of a circle.\n";
   cout << fixed << setprecision(2);
   do
   {
      // Get the radius and display the area.
      cout << "Enter the circle's radius: ";
      cin >> radius;
      cout << "The area is " << (PI * radius * radius);
      cout << endl;
```