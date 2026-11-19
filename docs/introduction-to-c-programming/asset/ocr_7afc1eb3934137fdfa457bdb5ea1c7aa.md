# if-else Conditional Code Examples

ifelseExample1.cpp

```
// if-else Conditional Example 1

#include <iostream>

int main() {
  int counter;

  cout << "if-else Conditional Example 1" << endl << endl;
  cout << "Enter a number: ";
  cin >> counter;

  if (counter > 100)
    cout << "The number is > 100." << endl;
  else
    cout << "The number is <= 100." << endl;

  cout << endl << "Enter another number: ";
  cin >> counter;

  if (counter > 100)
    cout << "The number is > 100." << endl;
  else if (counter <= 0)
    cout << "The number is <= 0." << endl;
  else
    cout << "The number is between 0 and 100." << endl;

  return 0;
}
```

Possible modifications to this sample program that you can try as separate exercises:

+   * Get an integer value from the user and display a message only if the value entered was less than 0.
+   * Get an integer value from the user and display a message only if the value entered was less than or equal to 0.