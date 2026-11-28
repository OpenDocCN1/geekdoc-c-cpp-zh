The variable critter is assigned a value before it is declared. You can correct the program by moving the statement critter = 62.7; to the line after the variable declaration.

+   11, 5, 24, 2

+   Integer division. The value 5 will be displayed.

# Chapter 3

+   iostream

+   The stream extraction operator

+   The console (or keyboard)

+   True

+   3

+   cin >> miles >> feet >> inches;

+   Include one or more cout statements explaining what values the user should enter.

```
```cpp
#include <iostream>
using namespace std;

int main()
{
   double pounds, kilograms;

   cout << "Enter your weight in pounds: ";
   cin >> pounds;
   // The following line does the conversion.
   kilograms = pounds / 2.2;
   cout << "Your weight in kilograms is ";
   cout << kilograms << endl;
   return 0;
}
```
```

+   A) *
+   B) same
+   C) same

+   Value
+   21
+   2
+   31
+   5
+   24
+   2
+   69
+   0
+   30