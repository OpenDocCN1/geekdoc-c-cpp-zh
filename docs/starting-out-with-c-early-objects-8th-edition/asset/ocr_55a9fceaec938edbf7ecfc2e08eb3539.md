2.26 The variable `critter` is assigned a value before it is declared. You can correct the program by moving the statement `critter = 62.7;` to the line after the variable declaration.

+   2.27 11, 5, 24, 2

2.28 Integer division. The value 5 will be displayed.

# Chapter 3

+   3.1 iostream

+   3.2 The stream extraction operator

+   3.3 The console (or keyboard)

+   3.4 True

+   3.5 3

+   3.6 `cin >> miles >> feet >> inches;`

3.7 Include one or more `cout` statements explaining what values the user should enter.

```
3.8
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

+   3.9 A) *
+   B) same
+   C) same

+   3.10 Value
+   21
+   2
+   31
+   5
+   24
+   2
+   69
+   0
+   30